# Applied AI Solutions for Business and Technology<br>
**Pradeep Pingili**<br>
CIS 5523 | Portfolio<br>

## Reflection<br>
This course gave me practice with the decisions that go into a machine learning project, from preparing the data to explaining the results. In Module 1, I worked with California housing data and plotted median income against median house value. I compared linear regression, a decision tree, and a random forest using root mean squared error. Since the error was reported in the same units as the house values, I could make sense of the size of the prediction errors. In Module 2, I trained a classifier to recognize handwritten 3s. The confusion matrix showed me how often it missed a 3 and how often it labeled another digit as a 3. Looking at those mistakes helped me understand what precision and recall tell me about a model.<br>

Module 3 gave me practice preparing data for support vector machines. The Wine dataset had measurements on different scales, so I scaled the features before comparing models. I tried different values for C and gamma to see how the settings affected classification. In Module 4, I used cross-validation to compare decision tree settings on the training data and kept the test examples separate until I had chosen a model. I could apply that process to a feature that flags duplicate bug reports. Older reports could be used for training, and newer reports could show whether the feature matches issues correctly. Someone on the team could review a suggested match before closing either report.<br>

In Module 5, I expected principal component analysis to shorten training for both models because it gave them fewer features to process. The SGD classifier trained faster after PCA, while the random forest took longer. That result taught me to measure the effect of a change before assuming it saves time. I used t-SNE to plot handwritten digits in two dimensions. Seeing where groups overlapped helped me understand why some digits might be harder to separate. The ethics discussion gave me a reason to pay attention to what happens after a model makes a mistake, especially when someone has to wait longer or do extra work because of the result.<br>

In Module 6, I built a neural network in Keras to recognize handwritten digits. I scaled the pixel values, experimented with the learning rate, and used TensorBoard to follow the training and validation curves. Early stopping gave me a way to end training after the validation loss went several rounds without improving. In Module 7, I cleaned SMS messages and used Bag-of-Words to turn the words into counts. My spam filter reached 98.3 percent accuracy, but the confusion matrix showed that 19 spam messages got through. Preparing the text and reviewing the missed messages helped me see how choices about the input affect what the model can pick up.<br>
Putting the seven projects together in Module 8 gave me practice explaining what I tried, how I checked it, and what I might change. I could use those skills at work to test a tool that sorts support tickets. A message about an app crashing during a password reset might be sent to the login team because it mentions a password. I would review tickets that staff had to move and look for mistakes that came up more than once. If crash reports kept landing in the login queue, I could use those examples to improve the tool and test the change on newer tickets. Giving staff a way to correct the category would keep a mistake from holding up a customer’s request. The course helped me see how work on data preparation, model tuning, and evaluation carries over into deciding whether a tool is ready for people to use.<br>

## AI Statement<br>
I used generative AI to explain Python errors, check syntax, and understand model settings in Colab. In Project 5, it helped me think through why PCA reduced training time for the SGD classifier while the random forest took longer. I checked that explanation against the times recorded in my notebook. In Project 6, I looked up what the Keras warning about passing input_shape to Flatten meant. The suggested syntax was to put an Input layer first so the model declares the image shape there. In Project 7, I used AI to understand the Hugging Face warning about downloading the SMS dataset without signing in. The warning was about download limits, and the dataset still loaded. When I received a code suggestion, I checked it against the surrounding cells, reran the step, and reviewed the output before using the result to explain what happened or moving on to the next task.<br>

## Projects Completed in This Course<br>

### Project 1 Chapter 1: Machine Learning Review<br>
I worked with California housing data to see how well different models could predict home values. I mapped median house values and plotted them against median income. I compared the errors from linear regression, a decision tree, and a random forest, then reviewed results from grid search and randomized search.<br>

### Project 2 Chapter 3: Classification<br>
I trained an SGD classifier to identify handwritten 3s in the MNIST dataset. I used a confusion matrix to count how many 3s the model missed and how many other digits it labeled as 3s. I reviewed precision and recall to see how well the classifier handled those two mistakes.<br>

### Project 3 Chapter 5: Support Vector Machines<br>
I used support vector machines to classify samples in the Wine dataset. I tested a linear model and scaled the features so their different measurement ranges would have less effect. I tried an SVM with an RBF kernel and used randomized search to compare values for both C and gamma.<br>
### Project 4 Chapter 6: Decision Trees<br>
I trained a decision tree to separate two groups of points shaped like moons. I used grid search with cross-validation to compare tree settings and checked the selected model on test data. I trained additional trees on smaller samples and used their votes to see how combining predictions affected accuracy.<br>

### Project 5 Chapter 8: Dimensionality Reduction<br>
I used PCA to reduce the number of features in handwritten digit images while retaining 95 percent of variance. I compared training times for a random forest and an SGD classifier before and after PCA. I used t-SNE to plot the digits and see which groups were hard to separate.<br>

### Project 6 Chapter 10: Artificial Neural Networks<br>
I built a neural network in Keras to recognize handwritten digits. I scaled the pixel values, tested different learning rates, and watched the training and validation curves in TensorBoard. I set up early stopping so training could end after the validation loss went a set number of rounds without improving.<br>

### Project 7 Chapter 16: Natural Language Processing<br>
I built an SMS spam filter by cleaning messages, splitting them into words, and turning them into word counts with Bag-of-Words. I trained a neural network in Keras and tested it on separate messages. It reached 98.3 percent accuracy, and the confusion matrix showed that 19 spam messages slipped through.<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1inlqJLokLRRqdcn1cF1PkULkvI2wp5WQ?usp=drive_link)<br>
