# High Level Algorithms

The name "Gym Burn" arises from machine learning models that are trained in "gyms" using the Burn framework. However, implementations are not strictly limited to using Burn. Torch is another great option that still works with the name.

- [IsThatARock](/is-that-a-rock.html): An algorithm that identifies the centers of rocks and craters in an area.

## Why Burn?

Burn is a Rust framework with no externally managed dependencies by default. The same framework can be used for training and inference, meaning the same crate used to train a model can be used by consumers to run the model exactly as intended. Furthermore, Burn natively uses `wgpu`, making it extremely trivial to run models on any platform. For even more performance, specific feature flags can be enabled depending on the hardware.
