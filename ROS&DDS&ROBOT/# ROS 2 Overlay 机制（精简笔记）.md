
### 结论

- **本质**：用 `source` 把覆盖层路径**插到环境变量最前面**，实现不改底层原版（Underlay）、同名包覆盖（Shadowing）、新包追加、关掉终端即复原。
    
- **执行顺序**：必须**先 Underlay、后 Overlay**（后 `source` 的路径排在最左边，优先级更高）。
    
    - 省事写法：`source ~/ros2_ws/install/setup.bash`（自动先拉底层，再调本层）。
        
    - 手动等效：先 `source /opt/ros/humble/setup.bash`，再 `source ~/ros2_ws/install/local_setup.bash`。
        
- **无需手动 `source` 单个包**：工作空间的 `local_setup.bash` 会自动按依赖顺序加载各包的脚本和环境钩子。
    

### 原理（文字流程）

1. **脚本分工与加载**：这两类 `.bash` 脚本均由 ROS 工具自动生成。`setup.bash` 负责先链式加载构建时记录的父层，再调用本层的 `local_setup.bash`；`local_setup.bash` 只加载当前这一层，并遍历各包的环境脚本与钩子。必须用 `source` 在当前终端执行，环境变量修改才会保留。
    
2. **变量前置与 `PATH` 边界**：脚本将覆盖层目录前置到 `AMENT_PREFIX_PATH`（包索引查找路径），并同步前置 `LD_LIBRARY_PATH`、`PYTHONPATH`、`CMAKE_PREFIX_PATH`，防止动态库、Python 模块和编译依赖串版。**`PATH` 只收录 `bin/` 下的通用命令（如 `ros2`）**；节点程序放在 `lib/包名/` 下，不进 `PATH`。
    
3. **`ros2` 只读查找规则**：`ros2` 不修改环境变量，只按 `AMENT_PREFIX_PATH` 从左到右读取各前缀的 `ament_index` 包索引。
    
    - **单包命令**（如 `ros2 run`、`ros2 pkg prefix`）：命中首个同名包前缀就**立即短路返回**，只去该前缀的 `lib/包名/` 下找程序；覆盖粒度是**包级**，覆盖层缺文件时不会回退到底层。
        
    - **全量命令**（如 `ros2 pkg list`）：**扫完全部路径**，同名包保留首个命中项、跳过底层项，同时保留底层独有包。