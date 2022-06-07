Welcome to the SenierProject wiki!

## Team Members

Kim Beom Seok (Gachon University - Software)

Ahn Jeong Woo (Gachon University - Software)
                                         
Chung Su Yeon (Gachon University - Software)

Kim Su Gyeong (Gachon University - Software)

## About Handwritten Mathematical Expressions Recognition
     
Our project takes pictures of handwritten expressions and makes them automatically recognized. 
A web server was created to build math recognition function project.
It's a rather difficult project, but we did it.

## Project Goals

* Building **training model** and **math recognition model**.
* Making a **Web Flask application** so user can upload the images and perform recognition.

## System Diagram

When an equation image is introduced using latex, it is converted into a **latex format** and rendered so that a clean equation image can be obtained.

<img width="995" alt="system diagram" src="https://user-images.githubusercontent.com/76080523/170022542-eca3f575-f276-44bb-92b1-978eb25bb6f7.png">


## Demo

![ezgif com-gif-maker](https://user-images.githubusercontent.com/76080523/167655598-aa748900-6ccc-4503-8563-bd14cee8af9e.gif)


![ezgif com-gif-maker](https://user-images.githubusercontent.com/76080523/167656646-99f5deb4-e868-4d32-81cb-db1918d0147f.gif)


## Dataset
download dataset

https://prod-aistages-public.s3.ap-northeast-2.amazonaws.com/app/Competitions/000043/data/train_dataset.zip
 
**Train dataset**

- **images folder**

involve 100000 formula images

![image](https://user-images.githubusercontent.com/84490836/171439517-4c358bce-eb58-49c9-87e0-a97550cdb843.png)


- **gt.txt**

latex information according to each formula images

![image](https://user-images.githubusercontent.com/84490836/171440233-57fa5acc-f8bd-4915-96f7-d11f2ed83e5d.png)


- **tokens.txt**

involve 245 symbols used in math

ex)0~9, +,-,*,/,lim,sin,cos,tan...

 
![image](https://user-images.githubusercontent.com/84490836/171440866-45299aa3-60bb-4c77-87da-f83cb2d92e88.png)


## Training

- **dataset**

**train dataset** : 40000 images, **validation dataset** : 10000 images

- **hyperparameter**

**batch_size**: 64, **num_epochs**: 50, **optimizer**: 'Adam', **lr**: 5e-4

**Loss** : cross entropy


## network

ResNet

<img width="300" height="400" alt="system diagram" src="https://user-images.githubusercontent.com/84490836/171443055-1a284fa1-fc7b-461e-9a04-e15b8cb60d68.png">
<img width="300" height="400" alt="system diagram" src="https://user-images.githubusercontent.com/92581635/172326332-209659d8-65e0-487d-81b4-4878fabd12ac.png">
<img width="300" height="400" alt="system diagram" src="https://user-images.githubusercontent.com/92581635/172326474-89dd4b95-e056-4d63-963a-76ff491d2b14.png">


## train result

![image](https://user-images.githubusercontent.com/84490836/171451205-113224db-2680-42ed-b1a7-10c039637616.png)


**graph**

![image](https://user-images.githubusercontent.com/84490836/171447575-bcfa317d-0297-4d3d-9065-a36bffb9b61b.png)


![image](https://user-images.githubusercontent.com/84490836/171447626-098afae8-7286-4108-b792-d56286b0107c.png)


![image](https://user-images.githubusercontent.com/84490836/171447699-6b2a3a95-13aa-4bd9-9dc1-8ddbff283b9f.png)


## **Evaluation**

```
test dataset: 5000 images

ground truth : latex in gt.txt


**Accuracy**

Symbol accuracy : 85%

Sentence accuracy : 74%
```

* **wrong case**


![image](https://user-images.githubusercontent.com/84490836/171679500-74944281-4186-43cc-bc85-e7ce2a6ce49b.png)

**predict :** = - 1 1 - 



![image](https://user-images.githubusercontent.com/84490836/171679798-a55fd7e2-028f-4921-a8eb-f6a4a62c2917.png)

**predict :** = \frac { K \angle 0 ^ { \circ } } { \sqrt { \left( 1 - \left( w T \right) ^ { 2 } \right)......



![image](https://user-images.githubusercontent.com/84490836/171679830-2809e192-6cb8-4cbf-8a7a-cbb8708be4db.png)

**predict :** \frac { y } { x ^ { 3 } } - \frac { x } { u } 


## Installation Environment

* Python 3.6 - OpenCV, FLASK



## Flask App

We use Flask App to build the web server

![image](https://user-images.githubusercontent.com/76080523/145774275-e2bbd6d7-3447-41e3-8783-ceb626fe6346.png)

<img width="710" alt="사진수정" src="https://user-images.githubusercontent.com/76080523/169690959-6ddcb516-df03-42e5-8dc7-2d3fd70b8c27.png">

### **How to run the Flask App locally**
```
virtualenv env
source env/bin/activate

# For window
set FLASK_APP=app.py
set FLASK_ENV=development
export FLASK_DEBUG=1
flask run

# For Ubuntu
export FLASK_APP=app.py
export FLASK_ENV=development
export FLASK_DEBUG=1
flask run
```
## How To Run Web Server

<img width="653" alt="사진수정1" src="https://user-images.githubusercontent.com/76080523/169691175-cd066c2c-220c-4a4e-b2ff-6f77fc2397ed.png">
<img width="612" alt="사진수정2" src="https://user-images.githubusercontent.com/76080523/169691463-0fd089a9-e8c5-4f6c-92eb-30df13afc478.png">



```
1. Make folder(name = 'uploads', 'predicts')

2. download pre-trained model, and locate model at senierProject folder
-> link: https://drive.google.com/file/d/12YrTMAf1CUbL3A3mnXDZEYwgY_RFwTu8/view?usp=sharing

3. Run app.py

4. Access the link that appears on the console

5. If you want to train, locate train_dataset at "train_Model\math_dataset"
-> run train.py
```

## Presentation

YouTube Link : https://youtu.be/TYapI7RWGsM