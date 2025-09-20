# SPGym Encoder Challenge Starter

Welcome to the SPGym Encoder Challenge!

## Challenge Task

Your goal is to build an **encoder** that helps the agent learn as fast as possible in the sliding puzzle environment.  
- **Implement your encoder in Python** in a file named `encoder.py`.
- Your encoder **must provide a class called `Encoder`** that can be imported with:

  ```python
  from encoder import Encoder
  ```

- The encoder will be **used frozen** (i.e., its parameters will not be updated during agent training).

## Getting Started

Set up your Python environment using your preferred tool. We support [uv](https://github.com/astral-sh/uv), `conda`, or Python's built-in `venv`. Use the provided `requirements.txt` for dependencies.

### Using `uv`

1. **Install uv** (if you haven't already):

   ```bash
   curl -Ls https://astral.sh/uv/install.sh | sh
   ```

2. **Install dependencies:**

   ```bash
   uv pip install -r requirements.txt
   ```

3. **(Optional) Create and activate a virtual environment:**

   ```bash
   uv venv
   source .venv/bin/activate
   ```

4. **Run your code:**

   ```bash
   python ppo.py
   ```

   Or use `uv` to run scripts directly:

   ```bash
   uv pip run python ppo.py
   ```

### Using `conda`

1. **Create and activate a conda environment:**

   ```bash
   conda create -n spgym-encoder python=3.9
   conda activate spgym-encoder
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run your code:**

   ```bash
   python ppo.py
   ```

### Using `venv`

1. **Create and activate a virtual environment:**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run your code:**

   ```bash
   python ppo.py
   ```

---

**Remember:**  
- Implement your encoder logic in `encoder.py`.
- The challenge will import your encoder with `from encoder import Encoder` and use it as a frozen module.
- Focus on making the agent learn as quickly as possible!

Good luck!
