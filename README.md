# Applied AI Solutions for Business and Technology<br>
**Pradeep Pingili**<br>
CIS 5523 | Portfolio<br>

## Reflection<br>
This course gave me practice making decisions at each step of a machine learning project, from looking at the data to explaining the results. In the California housing assignment, I plotted median income against median house value and compared the errors from several models. Seeing the errors in the same units as the house values helped me understand what the numbers meant. In the classification assignment, I used a confusion matrix to see when the model missed a handwritten 3 or mistook a different digit for a 3. That gave me a picture of where the classifier struggled.<br>

The support vector machine project helped me understand why scaling features matters when measurements have different ranges. I tried different settings and used cross-validation to compare them. In the decision tree assignment, I set aside test examples before tuning the tree. I can use that same habit when testing a feature that flags duplicate bug reports. Older reports could be used for training, and newer reports could show whether the feature matches issues correctly. Before closing a report, I would check whether the two reports describe the same bug.<br>

In the dimensionality reduction project, I expected PCA to save training time for both models. It helped the SGD classifier train faster, but the random forest took longer. The t-SNE plots gave me a way to look at the data by showing which handwritten digits grouped together and which groups overlapped. The neural network assignment gave me practice reading training and validation curves in TensorBoard. Early stopping helped me see how a training run can end once the model stops improving on the validation examples.<br>

The SMS spam project brought together text cleaning, feature preparation, and model evaluation. I turned messages into word counts and checked the confusion matrix after training. The model got 98.3 percent accuracy, but 19 spam messages got through. At work, I could use the same approach to check a tool that sorts support tickets. A ticket about an app crashing during a password reset could go to the login team because it mentions a password. Reviewing tickets that staff move to another team could show where the tool needs work. The course discussion about AI ethics gave me another reason to look at those mistakes. When a tool gets a result wrong, someone has to deal with the delay, so staff should have an way to correct it.<br>

## AI Statement<br>
I used generative AI to explain Python errors, check syntax, and understand model settings in Colab. In Project 5, it helped me think through why PCA reduced training time for the SGD classifier while the random forest took longer. I checked that explanation against the times recorded in my notebook. In Project 6, I looked up what the Keras warning about passing input_shape to Flatten meant. The suggested syntax was to put an Input layer first so the model declares the image shape there. In Project 7, I used AI to understand the Hugging Face warning about downloading the SMS dataset without signing in. The warning was about download limits, and the dataset still loaded. When I received a code suggestion, I checked it against the surrounding cells, reran the step, and reviewed the output before using the result to explain what happened or moving on to the next task.<br>

## Projects Completed in This Course<br>

### Project 1 Chapter 1: Machine Learning Review<br>
**File:** `Project_01_Machine_Learning_Review_Pingili.docx`<br>
I worked with California housing data to see how well different models could predict home values. I mapped median house values and plotted them against median income. I compared the errors from linear regression, a decision tree, and a random forest, then reviewed results from grid search and randomized search.<br>

### Project 2 Chapter 3: Classification<br>
**File:** `Project_02_Classification_Pingili.ipynb`<br>
I trained an SGD classifier to identify handwritten 3s in the MNIST dataset. I used a confusion matrix to count how many 3s the model missed and how many other digits it labeled as 3s. I reviewed precision and recall to see how well the classifier handled those two mistakes.<br>

### Project 3 Chapter 5: Support Vector Machines<br>
**File:** `Project_03_Support_Vector_Machines_Pingili.ipynb`<br>
I used support vector machines to classify samples in the Wine dataset. I tested a linear model and scaled the features so their different measurement ranges would have less effect. I tried an SVM with an RBF kernel and used randomized search to compare values for both C and gamma.<br>

### Project 4 Chapter 6: Decision Trees<br>
**File:** `Project_04_Decision_Trees_Pingili.ipynb`<br>
I trained a decision tree to separate two groups of points shaped like moons. I used grid search with cross-validation to compare tree settings and checked the selected model on test data. I trained additional trees on smaller samples and used their votes to see how combining predictions affected accuracy.<br>

### Project 5 Chapter 8: Dimensionality Reduction<br>
**File:** `Project_05_Dimensionality_Reduction_Pingili.ipynb`<br>
I used PCA to reduce the number of features in handwritten digit images while retaining 95 percent of variance. I compared training times for a random forest and an SGD classifier before and after PCA. I used t-SNE to plot the digits and see which groups were hard to separate.<br>

### Project 6 Chapter 10: Artificial Neural Networks<br>
**File:** `Project_06_Artificial_Neural_Networks_Pingili.ipynb`<br>
I built a neural network in Keras to recognize handwritten digits. I scaled the pixel values, tested different learning rates, and watched the training and validation curves in TensorBoard. I set up early stopping so training could end after the validation loss went a set number of rounds without improving.<br>

### Project 7 Chapter 16: Natural Language Processing<br>
**File:** `Project_07_Natural_Language_Processing_Pingili.ipynb`<br>
I built an SMS spam filter by cleaning messages, splitting them into words, and turning them into word counts with Bag-of-Words. I trained a neural network in Keras and tested it on separate messages. It reached 98.3 percent accuracy, and the confusion matrix showed that 19 spam messages slipped through.<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1inlqJLokLRRqdcn1cF1PkULkvI2wp5WQ?usp=drive_link)<br>
