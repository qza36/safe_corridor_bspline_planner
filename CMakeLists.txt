cmake_minimum_required(VERSION 3.8)
project(safety_corridor_bspline_planner)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(nav2_core REQUIRED)
find_package(pluginlib REQUIRED)

# ############# #
# 添加插件库 #
# ############# #
add_library(sc_bspline_planner_plugin SHARED
        src/sc_bspline_planner.cpp)
target_include_directories(sc_bspline_planner_plugin PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>)
ament_target_dependencies(sc_bspline_planner_plugin
        rclcpp
        nav2_core
        nav2_util
        nav_msgs
        nav2_costmap_2d
        geometry_msgs)

# ################################## #
# 导出并注册插件                       #
# ################################## #
pluginlib_export_plugin_description_file(nav2_core plugins.xml)

install(TARGETS
        sc_bspline_planner_plugin
        ARCHIVE DESTINATION lib
        LIBRARY DESTINATION lib
        RUNTIME DESTINATION bin)

install(DIRECTORY include/
        DESTINATION include/)

install(FILES
        plugins.xml
        DESTINATION share/${PROJECT_NAME})

ament_package()