# UE 调试可视化：UDebugDrawComponent + FDebugRenderSceneProxy

## 一、这是哪一类功能

**UE 的 Primitive 调试可视化**：用一个不参与游戏逻辑的 PrimitiveComponent，把一批数据组装成 `FMeshBatch`，交给渲染线程在场景里画出来，并受某个 Show Flag 控制显示开关。

引擎里的标准同类实现就是导航网格的调试绘制：

| 场景 | 组件 | 场景代理 |
| --- | --- | --- |
| 引擎 Recast | `UNavMeshRenderingComponent : UDebugDrawComponent` | `FNavMeshSceneProxy : FDebugRenderSceneProxy` |
| 本项目 GravityNav | `UGravityNavRenderingComponent` | `FGravityNavSceneProxy` |
| EQS | `UEQSRenderingComponent` | `FEQSSceneProxy` |
| GameplayDebugger | `UGameplayDebuggerRenderingComponent` | `FGameplayDebuggerCompositeSceneProxy` |

要造这个功能，照抄引擎 `NavigationSystem/Public/NavMesh/NavMeshRenderingComponent.h` 的结构即可。

## 二、继承什么、重写什么

### 第一层：组件（游戏线程与渲染线程的粘合层）

继承 `UDebugDrawComponent`（`Engine/Classes/Debug/DebugDrawComponent.h`）。

必须重写：

| 方法 | 作用 | 不写的后果 |
| --- | --- | --- |
| `CreateDebugSceneProxy()` | 唯一的数据出口，返回你的 proxy 或 `nullptr` | 什么都不画 |
| `CalcBounds()` | 告诉引擎绘制范围 | 退化成原点，被错误剔除或显示异常 |

通常要重写：

| 方法 | 作用 |
| --- | --- |
| `OnRegister()` | 注册时准备数据（引擎的 NavMesh 组件在这里起定时器） |
| `OnUnregister()` | 释放 GT 侧缓存 |

构造函数里必做的四件事：`SetCollisionEnabled(NoCollision)`、`SetCanEverAffectNavigation(false)`、`SetGenerateOverlapEvents(false)`、`bSelectable = false`。

### 第二层：场景代理（渲染线程）

继承 `FDebugRenderSceneProxy`（`DebugRenderSceneProxy.h`）。它已经把 `FPrimitiveSceneProxy` 的骨架写好，还自带 `Lines` / `Spheres` / `Meshes` 三个便捷容器。

| 方法 | 作用 |
| --- | --- |
| `GetViewRelevance()` | **必须**。决定这一帧画不画：`bDrawRelevance = ShowFlags.Navigation && IsShown(View)` |
| `GetDynamicMeshElements()` | **可选**。只往基类容器里塞东西就不用写；要自己管顶点/索引缓冲才写 |
| `GetTypeHash()` | 建议重写，给一个稳定唯一值 |

分工要点：路径线这类少量内容直接用基类 `Lines/Spheres`；节点面片这种量大、要复用 RHI 缓冲的才自己实现 `GetDynamicMeshElements`。

## 三、要提供什么数据

| 数据 | 用在哪 | 注意 |
| --- | --- | --- |
| 世界空间顶点 + 索引 | `FDynamicMeshVertex` / `FDynamicMeshIndexBuffer32` | 索引按 `PT_TriangleList`（每格 6 个）和 `PT_LineList`（每边 2 个）分段 |
| 材质 | `FColoredMaterialRenderProxy(GEngine->DebugMeshMaterial->GetRenderProxy(), FLinearColor)` | 颜色 alpha 决定透明度 |
| 包围盒 | 每个 section 的 `FBox` + `CalcBounds` | 视锥剔除全靠它 |
| 抬升量 | `DrawOffset` | 不抬高会和表面 z-fighting |
| 版本键 | `NavNodeRef` / `Prefix` / tile 引用 | 决定 RHI 缓冲能否复用 |
| show flag | `EngineShowFlags.Navigation` | 想用别的开关就换这里 |

## 四、实现流程

按这个顺序写：

```cpp
// 1) 组件
UCLASS(Transient)
class UMyDebugDrawComponent : public UDebugDrawComponent
{
    GENERATED_BODY()
public:
    UMyDebugDrawComponent();                                  // 关碰撞/关导航/不可选
    virtual FBoxSphereBounds CalcBounds(const FTransform&) const override;
protected:
    virtual void OnUnregister() override;                     // 释放 GT 缓存
    virtual FDebugRenderSceneProxy* CreateDebugSceneProxy() override;
};
```

```cpp
// 2) 代理
class FMySceneProxy final : public FDebugRenderSceneProxy
{
public:
    FMySceneProxy(const UPrimitiveComponent* C, const FMyData& Data);   // 只收值数据
    virtual FPrimitiveViewRelevance GetViewRelevance(const FSceneView* View) const override;
    virtual void GetDynamicMeshElements(const TArray<const FSceneView*>&, const FSceneViewFamily&,
        uint32, FMeshElementCollector&) const override;                 // 简单内容可省
    virtual SIZE_T GetTypeHash() const override;
};
```

```cpp
// 3) 数据出口
FDebugRenderSceneProxy* UMyDebugDrawComponent::CreateDebugSceneProxy()
{
    if (!Owner || !Owner->IsDrawingEnabled()) return nullptr;  // 组件级开关
    const auto Data = Owner->ReadSnapshot();                    // GT 上读成值
    if (!Data || Data->Empty()) return nullptr;
    return new FMySceneProxy(this, *Data);
}

// 4) 可见性（P 键真正生效的地方）
FPrimitiveViewRelevance FMySceneProxy::GetViewRelevance(const FSceneView* View) const
{
    FPrimitiveViewRelevance R;
    R.bDrawRelevance = View->Family->EngineShowFlags.Navigation && IsShown(View);
    R.bDynamicRelevance = true;
    R.bSeparateTranslucency = R.bNormalTranslucency = R.bDrawRelevance;  // 半透明必需
    return R;
}
```

### 挂载方式三选一

1. 普通 Actor：构造函数里 `CreateDefaultSubobject<UMyDebugDrawComponent>(TEXT("Draw"))`。
2. 挂在别人的 Actor 上：覆写父类工厂，例如 `ANavigationData::ConstructRenderingComponent()` 里 `NewObject<>(this, TEXT("GravityNavRendering"), RF_Transient)`，引擎会存进 `RenderingComp` 并注册。
3. 运行时临时加：`NewObject` + `RegisterComponent()`。

### 刷新

数据变化就调 `MarkRenderStateDirty()`，会重新走 `CreateDebugSceneProxy`。顶点数变了必须重建，不能用 `MarkRenderDynamicDataDirty()`。

## 五、线程铁律

1. **proxy 构造函数跑在渲染线程，只能碰值数据。** 不能解引用 `UObject`、`World`、快照指针；一律在 GT 上读出后把数组拷贝进去。
2. **RHI 资源不能随 proxy 直接销毁**，用 `TRenderThreadStruct<FBuffers>` 共享（持有 `FStaticMeshVertexBuffers` + `FDynamicMeshIndexBuffer32` + `FLocalVertexFactory`），保证 GT 清缓存时不会拽掉正在用的缓冲。
3. **整个实现用 `#if UE_ENABLE_DEBUG_DRAWING` 包起来。** 关闭时 `CreateDebugSceneProxy` 返回 `nullptr`，无运行时开销。

## 六、四个常见错误

1. 不重写 `CalcBounds` → 不显示或被错误剔除。
2. 忘了 `bSeparateTranslucency` / `bNormalTranslucency` → 半透明面片整个消失。
3. `CreateDebugSceneProxy` 里没判空 → 空数据时构造 proxy 崩溃。
4. 每次重建都重新建 VF/IB → 卡顿；用「数据版本键 → 已建 section」的 map 复用，并 `ParallelFor` 并行构建缺失部分。

## 七、Show Flag 与 P 键（为什么按 P 能显示）

1. 编辑器快捷键表把 `P` 绑到 show flag `Navigation`：
   `Engine/Source/Editor/UnrealEd/Private/EditorShowFlags.cpp:56`
   ```cpp
   EngineFlagsChords.Add("Navigation", FInputChord(EKeys::P));
   ```
2. `ANavigationData::bEnableDrawing`（`NavigationData.h`，注释：*"drawing itself when requested as part of show navigation"*）作为组件级开关，由 `IsDrawingEnabled()` 返回。
3. 组件 `CreateDebugSceneProxy()` 检查开关 + 数据非空后创建 proxy。
4. proxy 的 `GetViewRelevance()` 读 `EngineShowFlags.Navigation`，为 false 时即便 proxy 已建也不绘制。

按 P 不显示的排查顺序：在 PIE 里按的（该快捷键只在编辑器视口生效）→ `UE_ENABLE_DEBUG_DRAWING` 关闭 → `bEnableDrawing` 为 false → 图为空 → 组件未注册。

## 八、本项目参考位置

- 组件与代理：[GravityNavRenderingComponent.h](file:///g:/UnrealProjects/LocalSpaceNav/Plugins/LocalSpaceNav/Source/Public/GravityNav/GravityNavRenderingComponent.h) / [GravityNavRenderingComponent.cpp](file:///g:/UnrealProjects/LocalSpaceNav/Plugins/LocalSpaceNav/Source/Private/GravityNav/GravityNavRenderingComponent.cpp)
- 创建与刷新：`AGravityNavData::ConstructRenderingComponent()` / `RefreshDrawing()` / `SetDebugPath()`（[GravityNavData.cpp](file:///g:/UnrealProjects/LocalSpaceNav/Plugins/LocalSpaceNav/Source/Private/GravityNav/GravityNavData.cpp)）
- 数据来源：`FGravityNavSnapshot`（只读快照，查询与绘制共用）
- 引擎模板：`NavigationSystem/Public/NavMesh/NavMeshRenderingComponent.h`（`UNavMeshRenderingComponent` + `FNavMeshSceneProxy`）

---

一句话总结：**`UDebugDrawComponent` 负责「什么时候建」，`FDebugRenderSceneProxy` 负责「建好后怎么画」，中间靠一次 GT→RT 的值拷贝交接；show flag 在 `GetViewRelevance` 里读。**
