# TensorRT Inference Notes

## What Is TensorRT?

TensorRT is an inference engine designed to make model inference more efficient and provide higher throughput.

It does this through kernel optimization and other GPU-level performance improvements.

## Loading the Model

When loading the model, VRAM usage reached 97.51GB.

Some of that memory usage is likely from TensorRT, while the rest is from the model itself: Llama 3.1 8B FP4.

## Prompting the Model

I prompted the model to write a linked list in Rust, C++, and Python.

During this test, I observed the following:

- Temperature: 74°C
- Power usage: 79W
- GPU utilization: 96%
- CPU usage: one performance core reached 100%

## What I Tested

I tested the Llama 3.1 8B model, and the speed was about what I expected.

I still need to connect it to Open WebUI to verify speed and throughput in a more practical setup.

I also tested ChatGPT 120B, but I ran into token-related issues. I was able to use TensorRT as a serving engine across multiple laptops, but in my opinion, it was not as smooth as vLLM.

That said, this may have been due to my setup. NIM may be a better alternative for this use case.

Overall, memory and power usage were consistent with my other findings. VRAM appears to be the main bottleneck, not compute.

## SGLang

SGLang did not work with Open WebUI, so I skipped most of that testing.

However, the throughput seemed similar to vLLM.

Observed usage was consistent with the other tests:

- Power usage: around 30W
- Memory usage: around 104GB
- GPU utilization: around 96%

## Conclusion

For inference on NVIDIA hardware, I think NIM is a strong option and likely a good fit for production-style deployments.

If I had to choose a default serving engine for scaling to many users across GPU devices, I would choose vLLM.

For a single user, Ollama is still the easiest option. It just works.