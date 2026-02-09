# How to use ManipulationNet Scene Replica Scenes

This repository uses pre-generated **Replica scene files** stored as NumPy `.npz` files. Each file represents a single tabletop scene composed of multiple objects, their identities, and their 6-DoF poses.

## Scene File Contents

Each scene file is named by its scene ID:

scene_replica_scenes/scenes/<scene_id>.npz

Each `.npz` file contains **three arrays** that are listed below.

---

### model_names.npy

Example:
[
  '040_large_marker',
  '010_potted_meat_can',
  '006_mustard_bottle',
  '004_sugar_box',
  '035_power_drill'
]

#### Example URDF path resolved from a model name:

"object_sets/ycb/040_large_marker/fused/040_large_marker.urdf"

---

### poses.npy

Each row represents the pose of one object and aligns with model_names.

Pose Format:
[x, y, z, qx, qy, qz, qw]

Positions are expressed in world coordinates

---

### ids.npy

Example:
[5, 6, 7, 8, 9]

Integer identifiers for each object in the scene. Not really important but they are there. 

---

## Example usage in PyBullet

```python
def generate_replica_scene(self, table_height, replica_scene_id=1, replica_scene_path):
        # Get scene data
        full_scene_path = Path(replica_scene_path) / f"{replica_scene_id}.npz"
        data = np.load(full_scene_path, allow_pickle=True)

        model_names = data["model_names"]
        poses = data["poses"]  # [x, y, z, qx, qy, qz, qw]
        
        # Extracts the end of each model name path
        urdf_by_name = {p.stem: p for p in self.object_urdfs}

        # Place objects
        for model_name, pose7 in zip(model_names, poses):
            urdf = urdf_by_name[model_name]
            # EX. urdf: object_sets/ycb/040_large_marker/fused/040_large_marker.urdf
            
            x_, y_, z, qx, qy, qz, qw = pose7
            x = x_ + 0.15
            y = y_ + 0.15
            rot = Rotation.from_quat([qx, qy, qz, qw])

            # Load object
            pose = Transform(rot, np.r_[x, y, z])
            body = self.world.load_urdf(urdf, pose, scale=self.global_scaling * scale)

            # Adjust z so object sits on the table
            lower, upper = self.world.p.getAABB(body.uid)
            z_on_table = table_height + 0.5 * (upper[2] - lower[2]) + 0.002
            body.set_pose(pose=Transform(rot, np.r_[x, y, z_on_table]))

            self.world.step()
            self.wait_for_objects_to_rest(timeout=3.0)

        self.wait_for_objects_to_rest(timeout=3.0)

```
Objects are originally spawned in world coordinates. The center of the scene is around [0,0,0]. I applied some offset shift (the additional + 0.15 to x and y) for my simulation. 

This is how I have been generating these scenes into PyBullet. Some other notable code is here below.

```python
parser = argparse.ArgumentParser()
parser.add_argument("--replica-scene-id",type=str,default="1",help="")
```

```python
replica_scene_path = Path("scene_replica_scenes") / "scenes"
self.generate_replica_scene(table_height, self.replica_scene_id, replica_scene_path)
```

---


