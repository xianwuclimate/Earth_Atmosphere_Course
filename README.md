# Earth's Atmosphere
Repository for GEOS 4V08 Earth's Atmosphere at the University of Texas at Dallas
These instructions are written for undergraduate students. No prior programming experience is assumed. Please follow the steps carefully.

## Setup Instructions
In this course, we will use Python and Jupyter Lab to explore observations and simple models of Earth’s atmosphere. To make sure everyone has the same software, we will use Miniconda, which helps manage Python and its packages easily.

## Step 1. Install Miniconda

Anaconda is a popular distribution of Python for data science that simplifies package management. **Miniconda** is a lightweight version of Anaconda. It includes only the essentials: Python, the `conda` package manager, and a few basic packages. You will use `conda` to install and manage Python packages and environments for this class.  

👉 If you already have **Anaconda** or **Miniconda** installed on your computer (e.g., from another class), you can **skip this step** and go to **Step 2**.

### Download and Install
1. Go to the official Miniconda installation page:  
   [Miniconda Installation Guide](https://www.anaconda.com/docs/getting-started/miniconda/install)  

2. Under **Basic install instructions**, choose your operating system (**Windows** or **macOS/Linux**).  
   Check which processor your Mac has:
   - Click the **Apple icon** in the top-left corner → **About This Mac**.  
   - Note whether it says **Intel** or **Apple M1/M2/M3 (Apple Silicon)**.  
   You’ll need this information to choose the correct installer.

3. Download the **64-Bit Graphical Installer** that matches your operating system (and processor type if you are on a Mac).  

4. Run the installer:  
   - Agree to the license terms.  
   - Use the **default installation location** suggested by the installer.  
   - Click **Install** (this may take a few minutes).  

5. Once the installation finishes, click **Next**, then **Finish**.  

---

### Verify Installation (Important)

> **In case you are not familiar with the terminal or Anaconda Prompt:**  
> - On **macOS / Linux**, open **Terminal**  
> - On **Windows**, open **Anaconda Prompt**  
>  
> **All commands shown in the gray boxes below (including those in Step 2) must be copied and run in this window.**

1. Open a new **terminal** (macOS/Linux) or **Anaconda Prompt** (Windows).  
2. Copy and paste the command below, then press **Enter**:

```bash
conda
```

## Step 2. Set Up Your Earth's Atmosphere Course Environment 
These steps work for **both macOS and Windows (PC)** users.  
Examples for each operating system are provided where paths differ.

**1. Create a new folder for this course.** 
   For example, I use **macOS** and created a folder named 'EarthAtmos' under /Users/xianwu/Documents/python/teaching/ on my Mac.
   **Windows (PC) example:**  
   You might place this folder under: C:\Users\yourusername\Documents\

**2. Navigate to this directory. 
For example, on macOS:**
```
cd /Users/yourusername/Documents/EarthAtmos
```
**Windows (PC) example:**
```
cd Documents\EarthAtmos
```

**3. Add conda-forge Channel**
```
conda config --add channels conda-forge
```
**4. Create a New Python Environment**
Create environment with core packages only, let conda resolve dependencies

```
conda create -n EarthAtmos -c conda-forge python=3.11 jupyterlab xarray netcdf4 matplotlib numpy cartopy pandas h5netcdf xesmf cmocean scipy
```

**5. Activate your Environment**
```
conda activate EarthAtmos
```

Check your Python version
```
python --version
```

List environments:
```
conda env list
```

**(Not now)** In the future, if you need to install additional packages:
```
# Install NetCDF4 (specific version)
pip install netCDF4==1.6.2

# Reinstall dask
conda install dask --force-reinstall

# Check installed packages
conda list
```
## Step 3. Launch Jupyter Lab

### (You need to do this every time you want to start Jupyter Lab)
**1. Enter the course directory:**

**macOS example:**

```
cd /Users/xianwu/Documents/python/teaching/EarthAtmos
```

**Windows (PC) example:**
```
cd C:\Users\yourusername\Documents\EarthAtmos
```

**2. launch Jupyter lab**
```
jupyter lab
```
A new browser window or tab should open automatically with Jupyter Lab.

**3. Download the first notebook,** `EarthAtmos_Python_Setup_Test.ipynb`, from this GitHub repository. Save it in your course directory and rename it by adding your name at the end, so it can be submitted later as your homework assignment. For example: `EarthAtmos_Python_Setup_Test_Xian_Wu.ipynb`.
 
Run the cells by clicking the play button. Hope this will work for you!


## License

- Code in this repository is licensed under the [MIT License](./LICENSE).
- Written instructional content and figures are licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
