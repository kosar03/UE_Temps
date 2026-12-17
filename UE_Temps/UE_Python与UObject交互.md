# UE Python 与 UObject 交互：标准流程

> 结论先说：Python 不是"绕过 C++"，而是**通过反射（UClass / UFUNCTION / UPROPERTY）访问 UObject**。
> 凡是没被反射暴露的东西，Python 一律碰不到。所有写法都围绕这一条。

---

## 1. 运行环境与入口

- 依赖 **PythonScriptPlugin**（编辑器插件），解释器随引擎，5.x 通常为 3.11 系。
- **编辑器 Python 跑在游戏线程**，可安全直接读写 UObject，不需要 marshal；代价是卡住主线程。
- 常见入口：

| 入口 | 用法 |
|---|---|
| 编辑器控制台 | `py NavCore/radial_tiles.py seam` |
| Output Log → Python 模式 | 交互式，适合试 API |
| Tools → Execute Python Script | 执行 .py 文件 |
| 命令行 | `-ExecutePythonScript="D:/x.py"`（批处理/CI） |
| `init_unreal.py` | 放 Script 目录，编辑器启动自动执行 |

本仓库两种都在用：交互式 `py NavCore/radial_tiles.py`，以及 `create_fixed_map.py` 里的 `-ExecutePythonScript` 防重复判断。

---

## 2. 桥梁：`unreal` 模块

`import unreal` 后拿到的是反射生成的绑定，规则：

- ✅ 能调：`UFUNCTION(BlueprintCallable/BlueprintPure)`、`UPROPERTY(Edit*/BlueprintReadWrite)`、UENUM、UScriptStruct。
- ❌ 不能调：普通 C++ 方法、私有/受保护成员、模板容器原生 API（`TArray` 的 C++ 接口）、宏与内联函数。
- 想在 Python 里用某个 C++ 能力，正确做法是**在 C++ 侧加一个 `UFUNCTION(BlueprintCallable)` 包装**，而不是想办法"黑进去"。

---

## 3. 标准流程（六步骨架）

```python
import unreal

def run():
    # 1) 拿世界 / 子系统
    editor = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem)
    world = editor.get_editor_world()
    if not world:
        raise RuntimeError("No editor world")

    # 2) 找对象（优先用类过滤，而不是遍历全部再 isinstance）
    data = unreal.GameplayStatics.get_all_actors_of_class(world, unreal.GravityNavData)
    dst = data[0] if data else None
    if not dst:
        raise RuntimeError("GravityNavData not found")

    # 3) 读属性（反射名，snake_case）
    center = dst.get_editor_property("center")

    # 4) 改属性（事务 + 触发 PostEditChange）
    with unreal.ScopedEditorTransaction("Tune GravityNav"):
        dst.modify()
        dst.set_editor_property("cell_size", 32.0)

    # 5) 调 UFUNCTION
    path = dst.find_path_synchronously(start, goal)
    unreal.log(f"points={len(path.get_editor_property('path_points'))}")

    # 6) 刷新 / 保存
    unreal.SystemLibrary.execute_console_command(world, "BUILDPATHS")
    unreal.EditorAssetLibrary.save_loaded_asset(dst)

if __name__ == "__main__":
    run()
```

---

## 4. 对象获取 API 对照

| 目的 | API |
|---|---|
| 编辑器世界 | `unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem).get_editor_world()` |
| 生成/删除/选中 Actor | `unreal.get_editor_subsystem(unreal.EditorActorSubsystem)` |
| 按类取场景 Actor | `unreal.GameplayStatics.get_all_actors_of_class(world, unreal.XXX)` |
| 加载资产 | `unreal.load_asset("/Game/...")`、`unreal.EditorAssetLibrary.load_asset` |
| 资产存在性 | `unreal.EditorAssetLibrary.does_asset_exist(path)` |
| 执行控制台命令 | `unreal.SystemLibrary.execute_console_command(world, "BUILDPATHS")` |
| 新建/保存地图 | `unreal.EditorLoadingAndSavingUtils.new_blank_map` / `save_map` |
| 生成 Actor | `EditorActorSubsystem.spawn_actor_from_class(cls, loc, rot)` |
| 视口相机 | `UnrealEditorSubsystem.set_level_viewport_camera_info(eye, rot)` |
| 数学工具 | `unreal.MathLibrary.*`（`make_rot_from_x`、`get_up_vector` 等） |

---

## 5. 属性与命名规则

- 反射名统一转 **snake_case**：`CellSize → cell_size`，`bDrawTileBounds → draw_tile_bounds`。
- 枚举：`unreal.GravityNavField.FIXED_DIRECTION`（C++ 枚举值大写化）。
- 构造类型：`unreal.Vector(x,y,z)`、`unreal.Rotator(pitch=-45.0)`。
- 返回的数组/集合是包装对象：可 `len()`、可迭代，但不是 Python list。
- `get_editor_property` 只对**带 Edit/Blueprint 标记**的属性有效；改它才会走 `PreEditChange/PostEditChangeProperty`，从而触发导航重建等逻辑。
- 属性改名前先 `has_editor_property("x")` 检查，避免版本升级后脚本静默失效。

---

## 6. 修改对象的正确姿势

1. 包在 `with unreal.ScopedEditorTransaction("说明"):` 里 —— 支持撤销，批量修改一致。
2. 先 `obj.modify()` 再改 —— 让事务记录旧值。
3. 用 `set_editor_property`，**不要**直接改 Python 侧副本（改了也没写回 UObject）。
4. 改完要保存：资产 `save_loaded_asset`，地图 `save_map`。
5. 需要"立即生效"的逻辑（如导航重建）通常是 `PostEditChangeProperty` 里做的，所以走 `set_editor_property` 而不是直接写字段很关键。

---

## 7. 常见坑

| 坑 | 说明 / 对策 |
|---|---|
| 持有引用阻止 GC | Python 变量持有 UObject 会阻止回收；长脚本结束前置 `None` |
| 卡主线程 | 编辑器 Python 在游戏线程，重活会冻编辑器；分帧或交给 C++ |
| PIE 里拿不到对象 | PIE 对象属于 PIE World；用 `GameplayStatics` + PIE world，而非编辑器子系统 |
| 链式调用静默失败 | 返回 `None` 时后续调用报错位置偏移，逐段断言更省时间 |
| 非反射 API | 报 `no attribute` 就是没暴露，去 C++ 加 `UFUNCTION` |
| 路径不完整 | 资产路径必须 `/Game/...` 或 `/插件名/...`，不能相对路径 |
| 每帧逻辑 | 不要写；用 `register_slate_post_tick_callback` 也仅限调试 |

---

## 8. 本仓库的真实用法（可直接对照）

**`Content/Python/NavCore/radial_tiles.py`**：取编辑器世界 → 用 `GameplayStatics` 抓 `GravityNavData` 与 `StaticMeshActor` → `set_editor_property` 切调试开关 → `execute_console_command("BUILDPATHS")` → `find_path_synchronously` → `log` 输出统计。

**`Content/Python/NavCore/create_fixed_map.py`**：命令行 `-ExecutePythonScript` 防重复 → `new_blank_map` → `spawn_actor_from_class` 摆场景 → 保存地图。属于"脚本生成测试夹具"的标准范例。

---

## 9. 边界：什么该用 Python

- ✅ 批处理、验收脚本、截图、资产/关卡操作、调用已暴露的 C++ 接口。
- ❌ 性能敏感、每帧、复杂算法、需要访问非反射实现细节。

一句话记忆：**Python 能做的是"编排已暴露的 C++ 能力"，不是"扩展 C++ 能力"**。
