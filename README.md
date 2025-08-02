Download Link: https://assignmentchef.com/product/SOLVED-Assignment-3-cmput-328

<p>For Part 1, you are required to implement a Vision Transformer (ViT) and perform classification<br/>
tasks on the CIFAR-10 dataset. The file vit submission.py contains incomplete code for the ViT<br/>
model and the training function. Marks are allocated to different parts of the incomplete implementation, and your task is to complete the missing code and train the ViT model on the CIFAR-10<br/>
train dataset for submission.<br/>
You are given vit submission.py and vit main.py. Please do not make any changes to<br/>
vit main.py as you will not be submitting this file. vit submission.py provides the template<br/>
code to start your implementation with specific requirements in the comment sections. In addition<br/>
to completing the code for ViT training, there are a few additional requirements:<br/>
• During training, at least 3 data augmentation techniques must be applied.<br/>
• During training, a learning rate scheduler must be used.<br/>
Failure to meet any of the above requirements will result in mark deductions for the respective<br/>
parts.<br/>
1.1 Grading<br/>
Please note that your code will not be debugged during grading, and there is no runtime penalty<br/>
for this part. However, any submission that fails to run or achieves an accuracy below the<br/>
specified accuracy threshold will receive no marks. More details on the marking criteria for<br/>
Part 1 are provided below:<br/>
• Code (2.5% out of 5%): Your code will be assessed for correctness. All missing components<br/>
in vit submission.py must be completed to receive full marks for this part. Partial marks may<br/>
be assigned based on the correctness of the implementation.<br/>
• Accuracy (2.5% out of 5%): Your ViT model must achieve a minimum test accuracy of 65%<br/>
on the CIFAR-10 test dataset. Marks will not be scaled linearly, and any submission with a<br/>
test accuracy below 65% will receive no marks for this part.</p><p>For Part 2, you are required to implement an image captioning model using the Huggingface<br/>
Transformer library. Specifically, you will build a Sequence-to-Sequence (seq2seq) model that generates a text caption given an input image. This model will utilize a pretrained ViT (i.e. Google’s<br/>
ViT-Base) as the vision encoder and OpenAI’s GPT-2 as the text decoder. The model is to be<br/>
trained on the Flickr8k dataset. For your convenience, a download link for the Flickr8k dataset with<br/>
train and validation splits is provided via a Google Drive link.<br/>
You are given cap main.py and cap submission.py. Please do not make any changes to<br/>
cap main.py as you will not be submitting this file. cap submission.py has some template code<br/>
provided with hints to help you get started. You are free to modify the functions/classes and add<br/>
your own code, but your submission must return and save a trained image captioning model locally.<br/>
1<br/>
2.1 Grading<br/>
Please keep in mind that your code will not be debugged during grading. Again, there is no runtime<br/>
penalty for this part. Unlike Part 1, there will be no partial marks for Part 2. Any submission that<br/>
does not exceed the specified BLEU score threshold will receive no marks. Detailed marking<br/>
criteria are as follows:<br/>
• BLEU (5% out of 5%): Your best performing model will be evaluated over a hidden test<br/>
set. Any submission with a BLEU score &lt; 0.07% on the hidden test set will receive no marks<br/>
for this part. Marks will not be scaled linearly. You should assess the performance of your<br/>
model using the given validation set before submission, which should reflect the performance<br/>
of your model on the hidden test set.<br/>
3 Additional Information<br/>
3.1 Submission Guidelines<br/>
Submit a compressed zipfile as Assignment3-{Y ourCCID}.zip containing four files: a) your code<br/>
implementation for Part 1; b) your code implementation for Part 2; c) your trained ViT model for<br/>
Part 1; d) your trained image captioning model for Part 2. The zipfile structure should look like:<br/>
Assignment3-{Y ourCCID}.zip<br/>
vit submission.py<br/>
vit-cifar10-{YourCCID}.pt<br/>
cap submission.py<br/>
cap-vlm-{YourCCID}.pt<br/>
Additionally, given that the size of the trained models for this assignment are large. You will<br/>
need to upload your zipfile onto a Google Drive, and submit the link to the eClass Assignment 3<br/>
submission page. Please ensure that you have modified the general access of your submission to<br/>
”University of Alberta”, so that the TAs can access and download your submission for grading.<br/>
3.2 Collaboration Policy<br/>
This must be your own work. Do not share or look at the code of other students (whether they are<br/>
inside or outside the class). You can talk to others in the class about solution ideas (but detailed<br/>
enough that you are verbally sharing, hearing or seeing the code). You must cite online resources<br/>
that were referred to and to whom you talked with, in the comments of your programs.<br/>
The usage of ChatGPT is allowed, but not recommended. Additionally, if we have reason to<br/>
believe that they do not understand the solution that they have submitted, we reserve the right to<br/>
evaluate any student’s submission further through a viva.</p>

Contact Email: Contact@assignmentchef.com