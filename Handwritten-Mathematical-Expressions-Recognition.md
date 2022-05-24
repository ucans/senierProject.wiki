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

<img width="995" alt="system diagram" src="https://user-images.githubusercontent.com/76080523/170022542-eca3f575-f276-44bb-92b1-978eb25bb6f7.png">


## Demo

![ezgif com-gif-maker](https://user-images.githubusercontent.com/76080523/167655598-aa748900-6ccc-4503-8563-bd14cee8af9e.gif)


![ezgif com-gif-maker](https://user-images.githubusercontent.com/76080523/167656646-99f5deb4-e868-4d32-81cb-db1918d0147f.gif)


## Dataset

Handwritten math symbols dataset | Kaggle 
(https://www.kaggle.com/datasets/xainano/handwrittenmathsymbols)

-> It contains contain 100,000 formula image and latex


<img width="150" alt="image" src="https://user-images.githubusercontent.com/76080523/165264016-6703deab-5245-4c93-8da9-2d466067f694.png">
<img width="150" alt="image" src="https://user-images.githubusercontent.com/76080523/165264064-36f3d1e3-750c-4773-b83d-4bf2e3c65334.png">

## LaTex

When an equation image is introduced using **latex**, it is converted into a latex format and rendered so that a clean equation image can be obtained.


![image](https://user-images.githubusercontent.com/76080523/167590999-90edf3db-9dad-4ccb-8528-5f4e44f53b1b.png)


We bring images provided by this site [(Online Latex Equation Editor - Sciweavers)](http://www.sciweavers.org/free-online-latex-equation-editor)

```python
self.mode = 0 
        print(self.mode)
    
        image=pag.screenshot(region=(self.x1, self.y1+28, capture_width, capture_height))       
        self.showMainWidgets()

        imageq = ImageQt(image)
        pixmap = QtGui.QPixmap.fromImage(imageq)
        pixmap = pixmap.scaled(QtCore.QSize(660, 400), Qt.KeepAspectRatio, Qt.SmoothTransformation)

        self.label_capture.setPixmap(pixmap)
        self.setCursor(QtGui.QCursor(Qt.ArrowCursor))      
        self.showNormal()
        self.setWindowOpacity(1)

        data = ""
        data = inf.getLatext(image)[0]
        print(data)  
        self.latext.setText(data)
        
        urlString = "http://www.sciweavers.org/tex2img.php?eq=1%2Bsin%28mc%5E2%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0"
        url = urlparse(urlString)

        qs = dict(parse_qsl(url.query))
        qs['eq'] = data
        parts = url._replace(query=urlencode(qs))
        url = urlunparse(parts)
        
        img = urllib.request.urlopen(url).read()

        pixmap = QPixmap()
```
![image](https://user-images.githubusercontent.com/76080523/145786766-a9b52a9a-58b3-42ed-8089-94c94f453302.png)
![image](https://user-images.githubusercontent.com/76080523/145786802-f1ae5108-8889-4c83-b136-ede1a68fc8cc.png)

-> It outputs latex phrases as clean image files. Convert the handwritten image into a latex format with the model learned and output it back to a mathematical image.

## Installation Environment

* Python 3.6 - OpenCV, FLASK

## Training

Model : ICDAR2013 Benchmark (Scene Text Recognition) | Papers With Code 

(https://paperswithcode.com/sota/scene-text-recognition-on-icdar2013)

Using aster.pth model

<img width="500" alt="image" src="https://user-images.githubusercontent.com/76080523/165270626-983b646a-089c-489c-a06a-c018ed2e25e2.png">

Recognize numbers, math symbols, and characters

![image_0](https://user-images.githubusercontent.com/84490836/169922749-07eca8ac-8d99-4a7f-8d17-72bd0a0e1e57.png)



add training data 0-9,+,-,*,/,a~z

Handwritten math symbols dataset | Kaggle 
(https://www.kaggle.com/datasets/xainano/handwrittenmathsymbols)

train_set : 40000, val_set : 4000, test_set : 2000


* Before training

test_accuracy : 0.9656


* After training

learning rate=5e-3, epoch=20, batch=16

...

![image_1](https://user-images.githubusercontent.com/84490836/169929918-e55beb7b-d9f7-49fb-a5ea-1429fab96189.png)


test_accuracy : 0.9823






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

2. Run app.py

3. Access the link that appears on the console
```

## Presentation

YouTube Link : https://youtu.be/thCT-T8el_E