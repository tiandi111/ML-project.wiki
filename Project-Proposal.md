**Project proposal**
 
Project title: Food recognition and nutrients calculation system by Machine learning technique

Course: Machine learning with network

Name: Di Tian

UIN: 327003947

Statement: This proposal refers several papers, but the main idea is raised by the author independently.


**1.	Project Introduction:**

This project aims to develop an accurate algorithm which can accurately recognize different types of food and calculate the nutrients content, especially carbohydrate, protein and fat, in the food. This algorithm could be used to guide people to eat cleaner, healthier and more scientific. With this algorithm, we can develop an application either on ipad or mobile phone which provides an easy access for people to evaluate the nutrient value of their food.

**2.	Why is it needed?**

Particularly, this application could be used by diabetics to control carbohydrate intake, people who want to lose weight to control calorie intake and bodybuilders to better understand their diet plan. Since diabetics, especially type I patients, are unable or having trouble with producing insulin and other hormones related to blood glucose control, limit the intake of carbohydrate rigorously is necessary. But estimate the amount of carbohydrate by naked eyes is almost impossible. Moreover, the population of diabetics is growing tremendously nowadays. There are more than thirty millions diabetics in the US and more than one hundred millions diabetics in China! Thus, it is urgently needed to develop a tool to help diabetics control their diet and their life.

**3.	Method and expected result:**

This algorithm will apply both supervised and unsupervised learning methods. The system will first extract some key features of food images include but not limit to color, texture and BoF (bag-of-features). 

The algorithm will use color histogram as color feature of the images. Color histogram is a global feature which reflect the overall color distribution of the images. This feature can be very useful in food type recognition because many different type of food has entirely different color histogram, such as steak and vegetables.

Texture feature will be extracted by Gabor texture filter which can extract texture information of the images from different orientations and frequencies. We will only
analyze the central part of the images because the “Food-11” images usually include the container, such as bowl and plate, background and  other items, which could be regarded as "noise" for the food part.
	
Bag-of-features is a method which can extract some key features of the images. The method will first pick some key points using SIFT (Scale-invariant feature transform). The benefit of SIFT is that it can extract key points even under bad environment, such as dim light, clutter and partial occlusion. Then, we will construct a feature library by classifying key points into some classes. After we obtaining the feature library, we can classify food into different classes according to how much frequent the certain features appear in the image (very similar to text classification method — bag of words). 

After those key features are collected, the algorithm will then classify the food into a right type base on the features. SVM is a preferred classification method because it perform much better than neural network on small dataset.  

Finally, the system will calculate the nutrient content, such as carbohydrate, protein and fat, of the food. The present idea is to guide users to put a coin aside of food which serve as a metric to calculate the mass and quality of the food. Then, according to nutrition fact information stored in system, we can calculate the main nutrient content of the food in the image.

The expected result of this project is a high-performance algorithm which can accurately recognize most type of food and calculate the nutrient content in it. The target accuracy is 70% on fifty kinds of food, 85% on thirty kinds of food. The calculation error of nutrient content is less than 20%. Moreover, a formal paper is also a goal of this project. 

**4.	Data Description:**

The training and testing data of this system is images of different kinds of food. To be more precisely, is pixels of images. 

At the beginning of the project, I will choose some easily distinguishable images, such as images of fast food, to analyze. Once the algorithm become more mature and precisely, I will try some difficult pictures such as Chinese food and buffet.

At this stage, two dataset have been chosen to develop the prototype of this project. They are “Food-11” dataset and “”NUFOOD dataset. They are chosen because of following reasons: 1)the images in these two datasets are carefully labeled; 2)most of images come from real life, which make the algorithm applicable in daily life; 3)they both provide enough amount of training and testing data. 

**5.	Progress schedule:**

The project will be implementing on three stages.

**First stage——Prototype Designing and programming**	**Check point:1th October**

1.Preparing necessary knowledge, reference, programming language and the use of basic software. 
2.Finishing the prototype design and programming. 
3. Obtaining a baseline for the prototype on dataset “Food-11”	

**Seconde stage——Optimization and extension**  **15th November**

1.	Optimizing the algorithm to get better performance (accuracy, running time, space usage).
2.	Extending the scope of images that the algorithm can process (Chinese food, buffet, beverage). 	

**Third stage——Summary and paper writing**   **10th December**

1.	Summarizing the strength and defect of the algorithm and trying to improve it further.
2.	Writing paper.	

Currently, the first stage is going on, the prototype is close to finishing.
	
**6.	Reference:**

The main reference including:

[1] A FOOD IMAGE RECOGNITION SYSTEM WITH MULTIPLE KERNEL LEARNING
Taichi Joutou and Keiji Yanai, Department of Computer Science, The University of Electro-Communications

[2] A Novel SVM Based Food Recognition Method for Calorie Measurement Applications
Parisa Pouladzadeh, Gregorio Villalobos, Rana Almaghrabi, Shervin Shirmohammadi
Distributed Collaborative Virtual Environment Research Laboratory
University of Ottawa, Ottawa, Canada 

[3] A Food Recognition System for Diabetic Patients Based on an Optimized Bag-of-Features Model
Marios M. Anthimopoulos, Member, IEEE, Lauro Gianola, Luca Scarnato, Peter Diem,
and Stavroula G. Mougiakakou, Member, IEEE 
 
As developing the algorithm, more reference will be referred.

