# Room Design & The Platform Generator

DungeonsTower relies on **WorldEdit Schematics** (`.schem` or `.schematic`) to populate the rooms and hallways of your maze. To make designing these rooms perfectly accurate, the plugin includes a built-in **Platform Generator**.

## The Workflow: Designing a Room

### 1. Create a Platform
Stand in a safe area and generate a design platform. The plugin will create a glass cage outline indicating exactly where the walls, floor, and ceiling are.
```shell
# Create a platform for a specific shape (Variation 1)
/dt schematics platform create mymaze CORNER 1

# Or, generate templates for ALL missing shapes for a maze at once
/dt schematics platform create mymaze all