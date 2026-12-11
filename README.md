# Disease detection of plant leaf using Tensor flow
Disease detection of plant leaf using Tensor flow

## Running inference

The notebook targets legacy TensorFlow 1.x/TFLearn APIs, along with OpenCV, NumPy, Pillow, and Tkinter. Use an isolated local environment for this legacy stack.

The GUI expects a four-class checkpoint with the `plant` prefix in the notebook's working directory. The checkpoint files under other names in this repository are not verified drop-in replacements. Restore a trusted matching `plant` checkpoint, or run the notebook's training cell with its labeled datasets at `train/train1` and `test/test`. Keep the generated `plant.index`, `plant.meta`, and all `plant.data-*` shards together. The GUI will not make predictions if the checkpoint is missing or cannot be loaded.
