# Memoona - Warehouse Operations Centre

## Project Overview
Memoona module contains warehouse navigation and robot coordination components.

## Technologies
- C++
- Qt5 Widgets
- Ubuntu Linux

## Project Structure
- src/map_gui.cpp - Warehouse navigation graphical interface
- src/route_planner.cpp - Route planning
- src/traffic_manager.cpp - Traffic management
- src/process_manager.cpp - Process management
- src/deadlock_manager.cpp - Deadlock management

## Build
mkdir -p build
g++ -fPIC src/map_gui.cpp -o build/map_gui $(pkg-config --cflags --libs Qt5Widgets)

## Run
./build/map_gui
