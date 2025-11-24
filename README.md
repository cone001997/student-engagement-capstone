How to set up the environment:

If you don't have conda installed:
curl -L -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh

bash Miniconda3-latest-MacOSX-x86_64.sh

Open your terminal and type:
conda create -n student_capstone python=3.11 -y

Once the environment is create you have to activate it:
conda activate student_capstone

Install all required packages:
conda install numpy pandas matplotlib seaborn sqlite scikit-learn ipykernel -y

Register environment so vs-code and jupyter can use it:
python -m ipykernel install --user --name student_capstone --display-name "Python (student_capstone)"

Last step:
Open *.ipynb notebooks and click on Select Kernel --> student_capstone
