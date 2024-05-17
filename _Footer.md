# Introduction
Here, I will document the process from start to finish on how to use ML-Agents to train the agents we have created in Unity. If you are unfamiliar with ML-Agents, I recommend you first read the [Google](https://github.com/Unity-Technologies/ml-agents) documentation, which clearly explains how to train your own agents in Unity and provides numerous pre-trained examples for learning.

## Step 1
Navigate to the drive where ML-Agents is located. Assuming ML-Agents is on the E drive, you can use:
```bush
E:
```

## Step 2: Activate Conda Environment
You should have learned how to create a new conda environment from the [Google](https://github.com/Unity-Technologies/ml-agents/blob/develop/docs/Installation.md) documentation. You can use the following command to list all existing conda environments:
```bush
conda env list
```
Once you see the conda environment you want to use, you can activate it using:
```bush
conda activate environment_name
```
Replace environment_name with the actual name of your conda environment.

## Step 3: Navigate to the ml-agents Folder
Once in your conda environment, use the following command to navigate to the ml-agents directory:
```bush
cd path_to_ml-agents_folder
```
You can often type "ml" and press the "Tab" key to autocomplete the folder path.

## Step 4: Run the Project
To run the project, use:
```bush
tensorboard --logdir results
```
This will launch TensorBoard, and you can open the provided URL in your browser to see graphs and metrics related to your model.

# Congratulations! You have successfully trained your first agent!



























