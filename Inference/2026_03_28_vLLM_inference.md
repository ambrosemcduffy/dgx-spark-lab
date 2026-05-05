# vLLM Field Notes 
### What is vLLM
developed at Berkly aimed at making inference efficient and fast, design to help with speed and inferece.  

Memory hoarding if you have multiple users,  and issues with latency, which gives slower responses to the model, and there was issues with scaling as well. 

20x throughput performance. 

PageAttention: manages kv tokens(kv cache) divide memory into pages, and access only when it's needed.

- Page attention 
- Continous Batching
- Prefix Caching

### What is vLLM

vLLM is an inference engine designed to run large models efficiently. They focus on maximizing throughput and minimizing memory waste which I think is pretty cool. 

They are using attention algorithms that are memory efficient called PageAttention. 
PageAttention handles long sequences
The first docker ps I felt like was not needed maybe it is to see if the process is still running or 
it

### vLLM on memory

when I loaded the model using vLLM the memory was around 122.2GB which is interesting because the model I loaded was a 1.5B parameter model.

#### Running the model

When running the model the gpu utilization shot up to 96%, and the power as high is 35W
this is consistent with QWEN3-30B and it's tells me something very interesting LLMs are memory bound not compute unless ingesting large amount of texts but then again it's still memory bound not compute, and image generating models like diffusion, vae, or gans models are all compute bound which is interestin QWEN3-30B and it's tells me something very interesting LLMs are memory bound not compute unless ingesting large amount of texts but then again it's still memory bound not compute, and image generating models like diffusion, vae, or gans models are all compute bound which is interesting.

## What suprised me

What suprised me is while running the model only 2 cores was at 100% 3GHZ which means something in the background is using cpu compute.

#### Clean Boot

on a clean boot the memory is around 2.8GB then after running the Ollama OpenWebUI memory gets elevated to 3.49GB
after loaded vLLM with Qwen3-32B-NVFP4 after serving the model the memory gets to 122.75GB

#### vLLM vs Ollama
Ollama seems to run sequentially with multiple users and keep memory fairly low, vLLM however runs concurrently and can have multiple users at somwhat the same speed as the single user with Ollama which is pretty interesting. I assume the memory cost if for pageAttention, and for the preperation for multiple users. 

Also checked the difference within token count for a model gpt-oss20b and the difference is not much in fact the performance was the same with Ollama maybe having 1 or 5 tokens more than vLLM for single user use. Very curios.

### One last suprise 
When 2 user are using the spark to process an entire script (Terminator 2) the model gpt20B
I' noticed the model Throughput is super fast then slows down and the gpu power goes from 39W to 99W which I find very intesting. 

However after it done computing I'm guessing the watts goes done back to ~38W and it regains it's inference speed. Still very impressive. This could be a result on prefix caching.

