# Arena World Template (Gazebo Sim)

Built for **Gazebo Sim** (the "new" Gazebo — Harmonic/Ionic era), since that's
what pairs with ROS 2 (`ros_gz` / `ros_gz_bridge`). If you're actually on
**Gazebo Classic (11)**, the SDF syntax below mostly still works, but the
plugin names in `worlds/arena_world.sdf` (`gz-sim-*`) would need to change to
the classic equivalents (`libgazebo_ros_*`) — say the word and I'll port it.

## Layout

```
gazebo_arena/
├── worlds/
│   └── arena_world.sdf        # top-level world: includes everything below
└── models/
    ├── arena_walls/           # black rectangular wall enclosure
    ├── top_camera/            # static overhead camera
    ├── robot_blue/            # blue cuboid robot: AprilTag + 3D lidar
    │   └── materials/textures/apriltag_36h11_00000.png   # real tag36h11 id-0
    └── obstacle_box/          # static cuboidal obstacle
```

## Running it

```bash
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:/path/to/gazebo_arena/models
gz sim /path/to/gazebo_arena/worlds/arena_world.sdf
```

If you use this inside a ROS 2 workspace, drop the `models/` folder contents
under your package's `models/` dir and point `GZ_SIM_RESOURCE_PATH` at it via
your launch file, same as any other Gazebo model.

To view the overhead camera feed, bridge the topic with `ros_gz_bridge`:
```bash
ros2 run ros_gz_bridge parameter_bridge /overhead_camera/image@sensor_msgs/msg/Image@gz.msgs.Image
```
(topic bridging path may differ slightly by ros_gz version — check `gz topic -l` once the sim is running.)

## What to edit for "superficial" changes

Every place you're expected to touch is marked `<!-- <<< EDIT: ... -->`:

| Want to change...        | Edit...                                                        |
|---------------------------|-----------------------------------------------------------------|
| Arena floor size          | `worlds/arena_world.sdf` ground plane `<size>` **and** `models/arena_walls/model.sdf` (all 4 wall `<box><size>` + `<pose>`) |
| Wall height/thickness     | `models/arena_walls/model.sdf` — z of `<size>` and pose, and thickness dimension in each wall |
| Camera height / FOV       | `worlds/arena_world.sdf` (`top_camera` include `<pose>` z) and `models/top_camera/model.sdf` (`horizontal_fov`, image `width`/`height`) |
| Robot body size/color     | `models/robot_blue/model.sdf` — `chassis_collision`/`chassis_visual` |
| Robot start position      | `worlds/arena_world.sdf` — `robot_blue` include `<pose>` |
| AprilTag id/size/position | `models/robot_blue/model.sdf` — `apriltag_visual`; swap the PNG in `materials/textures/` for a different `tag36h11_XXXXX.png` to change the ID |
| Lidar channels/range/FOV  | `models/robot_blue/model.sdf` — `<sensor name="lidar3d">` block |
| Obstacle size/color/pos   | `models/obstacle_box/model.sdf` (size/color) and its `<include><pose>` in the world file (position); duplicate the `<include>` block with a new `<name>`/`<pose>` for more obstacles |

## Adding more robots

The world file already ships with **two** `robot_blue` instances (`robot_blue_1`,
`robot_blue_2`) plus a commented-out third as a copy-paste starting point.

To add another one, copy an `<include>` block in `worlds/arena_world.sdf`:

```xml
<include>
  <uri>model://robot_blue</uri>
  <name>robot_blue_4</name>          <!-- must be unique across the whole world -->
  <pose>-3 -3 0.15 0 0 0</pose>       <!-- its own start pose -->
</include>
```

Two things make this safe to duplicate:
- **`<name>` must be unique.** It's what turns one model.sdf into a distinct
  robot instance — reusing a name that already exists in the world will
  conflict with it instead of creating a new robot.
- **Sensor topics auto-namespace by that name.** The lidar/camera `<topic>`
  tags were deliberately left out of `model.sdf` so Gazebo generates topics
  like `/model/robot_blue_4/link/base_link/sensor/lidar3d/scan/points`
  automatically — every robot gets its own topic for free, no manual editing.

**Unique AprilTag per robot** (useful for telling robots apart from the
overhead camera): two options —
1. Duplicate `models/robot_blue/` into `models/robot_blue_2/`, change
   `<model name="robot_blue">` in its `model.sdf` to `robot_blue_2`, and swap
   the PNG in its `materials/textures/` for a different `tag36h11_XXXXX.png`
   (the AprilRobotics tag set has ids 0-586 for 36h11 — change the source
   filename `apriltag-imgs/tag36h11/tag36_11_XXXXX.png` before downloading).
2. Or keep one shared `robot_blue` model if you don't need visually distinct
   tags — e.g. you're identifying robots by known start pose/topic instead.

Option 1 is what you'd want if the overhead camera itself needs to visually
distinguish robots via tag ID.

## Adding more obstacles

Same pattern — the world file already has two `obstacle_box` instances plus
a commented-out third:

```xml
<include>
  <uri>model://obstacle_box</uri>
  <name>obstacle_box_5</name>
  <pose>0 2 0.25 0 0 0</pose>
</include>
```

All instances share one `models/obstacle_box/model.sdf`, so editing its
`<box><size>` resizes every obstacle at once. For obstacles of *different*
sizes, duplicate the folder (e.g. `obstacle_box_small/`) the same way as
the robot option above, give it its own `<model name="...">`, and `<include>`
that instead.

## Notes on the sensors

- **Camera**: static model, tilted 90° about Y (`pitch = 1.5707963`) in its
  world-file `<pose>` so it looks straight down (-Z) at the arena.
- **AprilTag**: this is a real `tag36h11` family tag (id 0), pulled from the
  official AprilRobotics tag image set — not a placeholder graphic — mounted
  flush on the robot's top face so the overhead camera can actually detect it.
- **Lidar**: `gpu_lidar` with 16 vertical channels (±15°) and 640 horizontal
  samples over 360°, i.e. a genuine 3D scan, not a flat 2D one. Mounted
  toward the rear of the robot's top so it doesn't occlude the tag.
