How to set up the environment:

Open your terminal and type:
conda create -n student_capstone python=3.11 -y

Once the environment is create you have to activate it:
conda activate student_capstone

Install all required packages:
conda install numpy pandas matplotlib seaborn sqlite ipykernel -y

Register environment so vs-code and jupyter can use it:
python -m ipykernel install --user --name student_capstone --display-name "Python (student_capstone)"

Last step:
Open *.ipynb notebooks and click on Select Kernel --> student_capstone
