Welcome to the SenierProject wiki!

## Team Members

Kim Beom Seok (Gachon University - Software)

Ahn Jeong Woo (Gachon University - Software)
                                         
Jeong Su Yeon (Gachon University - Software)

Kim Su Gyeong (Gachon University - Software)

## About Handwritten Mathematical Expressions Recognition
     
Our project takes pictures of handwritten expressions and makes them automatically recognized. 
A web server was created to build math recognition function project.
It's a rather difficult project, but we did it.

## Project Goals

* Building **training model** and **math recognition model**.
* Making a **Web Flask application** so user can upload the images and perform recognition.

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


Train the 0-9 and high school-level mathematical symbols

<img width="500" alt="image" src="https://user-images.githubusercontent.com/76080523/165268926-73ebb9ba-4519-4fe9-99ca-af3d02884e41.png">

## Flask App

We use Flask App to build the web server

![image](https://user-images.githubusercontent.com/76080523/145774275-e2bbd6d7-3447-41e3-8783-ceb626fe6346.png)

<img width="700" alt="제목 없음33" src="https://user-images.githubusercontent.com/76080523/145952322-ad1fc1ea-66eb-49fb-a984-a3b6e4b87b2e.png">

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

<img width="415" alt="제목 없음" src="https://user-images.githubusercontent.com/76080523/165267234-2bd2e11d-be2e-4cbc-ac91-689d5fa0dc1b.png">
<img width="395" alt="제목 없음3" src="https://user-images.githubusercontent.com/76080523/167657950-480a15e5-f91a-429b-9153-da0a22fe360f.png">


```
1. Make folder(name = 'uploads', 'predicts')

2. Run app.py

3. Access the link that appears on the console
```

## Presentation

YouTube Link : 