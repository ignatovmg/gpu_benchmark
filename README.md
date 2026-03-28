# GPU LLM inference benchmark

This was run using llm-benchmark and ollama and I spent almost 3$ on compute. For qwen-vl:32b context size had to be reduced to 16000 - didn't fit in memory otherwise.

## NVIDIA RTX PRO 6000 Blackwell Workstation Edition

### nemotron-3-super
```bash
-------Linux----------
{'id': '0', 'name': 'NVIDIA RTX PRO 6000 Blackwell Workstation Edition', 'driver': '580.126.09', 'gpu_memory_total': '97887.0 MB', 'gpu_memory_free': '96585.0 MB', 'gpu_memory_used': '664.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '34.0°C'}
Only one GPU card
Total memory size : 125.76 GB
cpu_info: AMD EPYC 9554 64-Core Processor
gpu_info: NVIDIA RTX PRO 6000 Blackwell Workstation Edition
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
nemotron-3-super
----------
Running custom-model
model_name =    nemotron-3-super
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            86.67 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            85.80 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            85.79 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            85.65 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            85.61 tokens/s
--------------------
Average of eval rate:  85.904  tokens/s
----------------------------------------
```

### qwen3-vl:32b
```bash
{'id': '0', 'name': 'NVIDIA RTX PRO 6000 Blackwell Workstation Edition', 'driver': '580.126.09', 'gpu_memory_total': '97887.0 MB', 'gpu_memory_free': '96585.0 MB', 'gpu_memory_used': '664.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '33.0°C'}
Only one GPU card
Total memory size : 125.76 GB
cpu_info: AMD EPYC 9554 64-Core Processor
gpu_info: NVIDIA RTX PRO 6000 Blackwell Workstation Edition
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:32b
----------
Running custom-model
model_name =    qwen3-vl:32b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            55.54 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            63.11 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            63.00 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            63.22 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            60.01 tokens/s
--------------------
Average of eval rate:  60.976  tokens/s
----------------------------------------
```

### qwen3-vl:8b
```bash
{'id': '0', 'name': 'NVIDIA RTX PRO 6000 Blackwell Workstation Edition', 'driver': '580.126.09', 'gpu_memory_total': '97887.0 MB', 'gpu_memory_free': '7388.0 MB', 'gpu_memory_used': '89861.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '42.0°C'}
Only one GPU card
Total memory size : 125.76 GB
cpu_info: AMD EPYC 9554 64-Core Processor
gpu_info: NVIDIA RTX PRO 6000 Blackwell Workstation Edition
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:8b
----------
Running custom-model
model_name =    qwen3-vl:8b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            205.20 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            203.39 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            204.32 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            203.97 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            192.41 tokens/s
--------------------
Average of eval rate:  201.858  tokens/s
----------------------------------------
```

## 2x NVIDIA RTX PRO 4000 Blackwell
### qwen3-vl:32b
```bash
------Linux----------
{'id': '0', 'name': 'NVIDIA RTX PRO 4000 Blackwell', 'driver': '580.142', 'gpu_memory_total': '24467.0 MB', 'gpu_memory_free': '23652.0 MB', 'gpu_memory_used': '335.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '26.0°C'}
{'id': '1', 'name': 'NVIDIA RTX PRO 4000 Blackwell', 'driver': '580.142', 'gpu_memory_total': '24467.0 MB', 'gpu_memory_free': '23984.0 MB', 'gpu_memory_used': '3.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '25.0°C'}
At least two GPU cards
Total memory size : 503.51 GB
cpu_info: AMD EPYC 7763 64-Core Processor
gpu_info: NVIDIA RTX PRO 4000 Blackwell
NVIDIA RTX PRO 4000 Blackwell
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:32b
----------
Running custom-model
model_name =    qwen3-vl:32b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            8.86 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            8.76 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            8.89 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            9.09 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            9.27 tokens/s
--------------------
Average of eval rate:  8.974  tokens/s
----------------------------------------
```

### qwen3-vl:8b
```bash
-------Linux----------
{'id': '0', 'name': 'NVIDIA RTX PRO 4000 Blackwell', 'driver': '580.142', 'gpu_memory_total': '24467.0 MB', 'gpu_memory_free': '613.0 MB', 'gpu_memory_used': '23374.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '36.0°C'}
{'id': '1', 'name': 'NVIDIA RTX PRO 4000 Blackwell', 'driver': '580.142', 'gpu_memory_total': '24467.0 MB', 'gpu_memory_free': '1144.0 MB', 'gpu_memory_used': '22843.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '33.0°C'}
At least two GPU cards
Total memory size : 503.51 GB
cpu_info: AMD EPYC 7763 64-Core Processor
gpu_info: NVIDIA RTX PRO 4000 Blackwell
NVIDIA RTX PRO 4000 Blackwell
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:8b
----------
Running custom-model
model_name =    qwen3-vl:8b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            35.90 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            36.80 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            36.32 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            36.00 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            39.83 tokens/s
--------------------
Average of eval rate:  36.97  tokens/s
----------------------------------------
```

## NVIDIA RTX A6000 
### qwen3-vl:32b [Context reduced to 16k!]
```bash
-------Linux----------
{'id': '0', 'name': 'NVIDIA RTX A6000', 'driver': '550.120', 'gpu_memory_total': '49140.0 MB', 'gpu_memory_free': '48299.0 MB', 'gpu_memory_used': '371.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '22.0°C'}
Only one GPU card
Total memory size : 503.55 GB
cpu_info: AMD EPYC 7542 32-Core Processor
gpu_info: NVIDIA RTX A6000
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
----------
Running custom-model
model_name =    qwen3-vl:32b-16k
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            30.74 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            30.69 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            30.13 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            30.24 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            30.38 tokens/s
--------------------
Average of eval rate:  30.436  tokens/s
----------------------------------------
```

### qwen3-vl:8b [Context reduced to 16k!]
```bash
{'id': '0', 'name': 'NVIDIA RTX A6000', 'driver': '570.211.01', 'gpu_memory_total': '49140.0 MB', 'gpu_memory_free': '48179.0 MB', 'gpu_memory_used': '372.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '28.0°C'}
Only one GPU card
Total memory size : 62.79 GB
cpu_info: QEMU Virtual CPU version 2.5+
gpu_info: NVIDIA RTX A6000
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:8b
----------
Running custom-model
model_name =    qwen3-vl:8b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            104.26 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            103.73 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            103.21 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            103.79 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            95.90 tokens/s
--------------------
Average of eval rate:  102.178  tokens/s
---------------------------------------
```

## NVIDIA RTX 6000 Ada Generation
### qwen3-vl:32b [Context reduced to 16k!]
```bash
-------Linux----------
{'id': '0', 'name': 'NVIDIA RTX 6000 Ada Generation', 'driver': '580.95.05', 'gpu_memory_total': '49140.0 MB', 'gpu_memory_free': '75.0 MB', 'gpu_memory_used': '48435.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '28.0°C'}
Only one GPU card
Total memory size : 1007.58 GB
cpu_info: AMD EPYC 9474F 48-Core Processor
gpu_info: NVIDIA RTX 6000 Ada Generation
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
----------
Running custom-model
model_name =    qwen3-vl:32b-16k
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            38.76 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            38.20 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            38.34 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            38.60 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            38.60 tokens/s
--------------------
Average of eval rate:  38.5  tokens/s
----------------------------------------
```

### qwen3-vl:8b [Context reduced to 16k!]
```bash
------Linux----------
{'id': '0', 'name': 'NVIDIA RTX 6000 Ada Generation', 'driver': '580.95.05', 'gpu_memory_total': '49140.0 MB', 'gpu_memory_free': '47970.0 MB', 'gpu_memory_used': '540.0 MB', 'gpu_load': '0.0%', 'gpu_temperature': '28.0°C'}
Only one GPU card
Total memory size : 1007.58 GB
cpu_info: AMD EPYC 9474F 48-Core Processor
gpu_info: NVIDIA RTX 6000 Ada Generation
os_version: Debian GNU/Linux 12 (bookworm)
ollama_version: 0.18.3
----------
running custom benchmark from models_file_path: custom.yml
Disabling sendinfo for custom benchmark
LLM models file path：custom.yml
Checking and pulling the following LLM models
qwen3-vl:8b
----------
Running custom-model
model_name =    qwen3-vl:8b
prompt = Summarize the key differences between classical and operant conditioning in psychology.
eval rate:            141.93 tokens/s
prompt = Translate the following English paragraph into Chinese and elaborate more -> Artificial intelligence is transforming various industries by enhancing efficiency and enabling new capabilities.
eval rate:            136.96 tokens/s
prompt = What are the main causes of the American Civil War?
eval rate:            138.02 tokens/s
prompt = How does photosynthesis contribute to the carbon cycle?
eval rate:            139.12 tokens/s
prompt = Develop a python function that solves the following problem, sudoku game.
eval rate:            129.47 tokens/s
--------------------
Average of eval rate:  137.1  tokens/s
----------------------------------------
```
