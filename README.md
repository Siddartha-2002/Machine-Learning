PCA - Effect of Retained Components on Information Loss
Overview

This project explores the impact of dimensionality reduction using Principal Component Analysis (PCA) on the MNIST digit classification task. Specifically, we investigate how retaining different numbers of principal components affects both the information loss and the performance of a classification model (logistic regression). By experimenting with various numbers of components, we evaluate how the number of components influences reconstruction quality and model accuracy, providing insights into the trade-off between dimensionality reduction and information retention.

Key Objectives

Apply PCA to reduce the dimensionality of the MNIST digit dataset.

Investigate the effect of retaining different numbers of principal components on classification performance and information loss.

Measure the accuracy, reconstruction error, and variance explained by the retained components.

Analyze the effect of dimensionality reduction on the overall information retention in the dataset.

Files
https://github.com/Siddartha-2002/Machine-Learning.git
24074693 ML code.ipynb: The main Python script containing code for applying PCA to the MNIST dataset, performing classification with logistic regression, and generating visualizations.

mnist_data.csv: The MNIST dataset used for this analysis (or similar dataset).

results/: Directory containing output files such as performance metrics, visualizations, and plots.

explained_variance_plot.png: Cumulative variance explained by PCA for varying numbers of components.

reconstructed_digits.png: Original and PCA-reconstructed digits for different numbers of principal components.

confusion_matrix.png: Confusion matrix of the classification performance with the best number of PCA components.

Prerequisites

Before running this project, make sure you have the following installed:

Python 3.x

Required libraries (listed below)

Running the Code

Prepare the dataset: Ensure that the mnist_data.csv file is present in the same directory as the script. This file should contain the MNIST digit dataset in a suitable format.

Run PCA Analysis: Execute the 24074693 ML code.ipynb script to:

Apply PCA to reduce the dimensionality of the dataset.

Train a logistic regression classifier on the PCA-transformed data.

Plot the cumulative explained variance and the reconstruction error for varying numbers of components.

Visualize original and reconstructed digits for different values of n_components.

Review Results: The script will generate plots that show the performance of the model based on different numbers of PCA components. You can find these in the results/ directory.

Evaluation Metrics

Accuracy: The percentage of correctly classified test samples.

Macro F1 Score: The harmonic mean of precision and recall for multi-class classification.

Reconstruction Error (MSE): The mean squared error between the original and reconstructed images, measuring how well the PCA preserves the original data.

Explained Variance: The proportion of the dataset's variance explained by the retained principal components.

Results Interpretation

The project compares the model's performance (accuracy and macro F1 score) and reconstruction quality (error) across different values of n_components. The results indicate a clear trade-off:

Retaining too few components leads to a loss of crucial information, causing a drop in classification accuracy and an increase in reconstruction error.

Increasing the number of components leads to better performance but requires more computational resources.

Conclusion

This project highlights the importance of choosing an appropriate number of principal components when applying PCA for dimensionality reduction. The analysis shows that retaining 30 components offers a good balance between model performance and information retention. By visualizing the explained variance and reconstruction error, we also observed the rapid drop in error as more components were retained, suggesting that PCA is effective at preserving key features with relatively few components.

License

This project is licensed under the MIT License - see the LICENSE
 file for details.
