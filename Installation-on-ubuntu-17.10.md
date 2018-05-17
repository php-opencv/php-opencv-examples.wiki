### Instructions for ubuntu 17.10:

#### 1. install opencv-3.4 (approximately 30 minuts)
```
apt update && apt install -y pkg-config cmake git && \
git clone https://github.com/opencv/opencv_contrib.git && \
git clone https://github.com/opencv/opencv.git && \
cd opencv_contrib && git checkout 3.4 && cd ../opencv && git checkout 3.4 && \
cd opencv && mkdir build && cd build && \
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D WITH_QT=OFF -D WITH_OPENGL=ON -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules .. && \
make -j6 && make install && \
ldconfig
```

#### 2. install php-opencv (approx. 5 minuts)

```
apt update && apt install -y pkg-config cmake git php php-dev && \
git clone https://github.com/php-opencv/php-opencv.git && \
cd php-opencv && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install && \
echo "extension=opencv.so" > /etc/php/7.1/cli/conf.d/opencv.ini
```

#### 3. install php-opencv-examples (approx. 1 minut)
```
git clone github.com/php-opencv/php-opencv-examples.git && cd php-opencv-examples
```
#### 4. start examples  (approx. 1 second)
```
php detect_face_by_dnn_ssd.php
```