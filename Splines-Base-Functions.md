## What are they

Spline is a curve defined by slices as shown in this awesome video.
So, to make then we use ```Spline Base Functions``` (or simply ```SBF```) named here as ```N_{ij}```

## The knot vector

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;U&space;=&space;(\underbrace{u_0}_{a}&space;\&space;\&space;\&space;&space;\underbrace{u_1}_{a}&space;\&space;\&space;\&space;\cdots&space;&space;\&space;\&space;\&space;\underbrace{u_{p-1}}_{a}&space;\&space;\&space;\&space;&space;\underbrace{u_p}_{a}&space;\&space;\&space;\&space;u_{p&plus;1}&space;\&space;\&space;\&space;&space;\cdots&space;\&space;\&space;\&space;&space;u_{n-1}&space;\&space;\&space;\&space;&space;\underbrace{u_{n}}_{b}&space;\&space;\&space;\&space;&space;\underbrace{u_{n&plus;1}}_{b}&space;\&space;\&space;\&space;&space;\cdots&space;&space;\&space;\&space;\&space;\underbrace{u_{n&plus;p-1}}_{b}\&space;\&space;\&space;\underbrace{u_{n&plus;p}}_{b})" title="\bg_white U = (\underbrace{u_0}_{a} \ \ \ \underbrace{u_1}_{a} \ \ \ \cdots \ \ \ \underbrace{u_{p-1}}_{a} \ \ \ \underbrace{u_p}_{a} \ \ \ u_{p+1} \ \ \ \cdots \ \ \ u_{n-1} \ \ \ \underbrace{u_{n}}_{b} \ \ \ \underbrace{u_{n+1}}_{b} \ \ \ \cdots \ \ \ \underbrace{u_{n+p-1}}_{b}\ \ \ \underbrace{u_{n+p}}_{b})" />
</p>

The quantity of ```a``` is the same quantity of ```b``` and we are going to say it's ```p+1```. So, we have the knot vector

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;U&space;=&space;(\underbrace{a&space;\&space;\&space;\&space;\&space;&space;a&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;a}_{p&plus;1}&space;\&space;\&space;\&space;\underbrace{u_{p&plus;1}&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;u_{n-1}}_{n-p-1}&space;\&space;\&space;\&space;\underbrace{b&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;b&space;\&space;\&space;\&space;\&space;b}_{p&plus;1})" title="\bg_white U = (\underbrace{a \ \ \ \ a \ \ \ \cdots \ \ \ a}_{p+1} \ \ \ \underbrace{u_{p+1} \ \ \ \cdots \ \ \ u_{n-1}}_{n-p-1} \ \ \ \underbrace{b \ \ \ \cdots \ \ \ b \ \ \ \ b}_{p+1})" />
</p>

Usually the values of ```a``` and ```b``` are ```0``` and ```1```.

From now on, we are going to show the equations using the value of ```j```, and they are valid for all ```0 <= j <= p```


## The definition

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{i0}(u)&space;=\begin{cases}1&space;\&space;\&space;\&space;\&space;\text{if}&space;\&space;u_{i}&space;\le&space;u&space;<&space;u_{i&plus;1}\\0&space;\&space;\&space;\&space;\&space;\text{else}\end{cases}&space;" title="\bg_white N_{i0}(u) =\begin{cases}1 \ \ \ \ \text{if} \ u_{i} \le u < u_{i+1}\\0 \ \ \ \ \text{else}\end{cases} " />
</p>

And the other functions are recursively defined as

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{ij}(u)&space;=&space;\dfrac{u-u_{i}}{u_{i&plus;j}&space;-&space;u_{i}}&space;\cdot&space;N_{i,j-1}(u)&space;&plus;&space;\dfrac{u_{i&plus;j&plus;1}-u}{u_{i&plus;j&plus;1}-u_{i&plus;1}}&space;\cdot&space;N_{i&plus;1,j-1}" title="\bg_white N_{ij}(u) = \dfrac{u-u_{i}}{u_{i+j} - u_{i}} \cdot N_{i,j-1}(u) + \dfrac{u_{i+j+1}-u}{u_{i+j+1}-u_{i+1}} \cdot N_{i+1,j-1}" />
</p>

Once we have the terms like ```u_{i+j}-u_{i}``` in the denominator and we can't divide by ```0```, we have to redefine this like:

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\begin{align*}N_{ij}(u)&space;&&space;=&space;\Lambda_{ij}&space;\cdot&space;(u-u_{i})&space;\cdot&space;N_{i,j-1}(u)&space;&plus;&space;\Lambda_{i&plus;1,j}&space;\cdot&space;(u_{i&plus;j&plus;1}-u)&space;\cdot&space;N_{i&plus;1,j-1}&space;\\\Lambda_{ij}&space;&&space;=&space;\begin{cases}\dfrac{1}{u_{i&plus;j}&space;-&space;u_{i}}&space;\&space;\&space;\&space;\&space;\text{if}&space;\&space;\&space;u_{i&plus;j}&space;\ne&space;u_{i}&space;\\\&space;\&space;\&space;\&space;\&space;\&space;0&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\text{else}&space;\end{cases}&space;\end{align*}&space;" title="\bg_white \begin{align*}N_{ij}(u) & = \Lambda_{ij} \cdot (u-u_{i}) \cdot N_{i,j-1}(u) + \Lambda_{i+1,j} \cdot (u_{i+j+1}-u) \cdot N_{i+1,j-1} \\\Lambda_{ij} & = \begin{cases}\dfrac{1}{u_{i+j} - u_{i}} \ \ \ \ \text{if} \ \ u_{i+j} \ne u_{i} \\\ \ \ \ \ \ 0 \ \ \ \ \ \ \ \ \ \text{else} \end{cases} \end{align*} " />
</p>

## Properties

Nices properties are 

1. <img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{ij}(u)&space;=&space;0&space;\&space;\&space;\&space;\&space;\forall&space;u&space;\notin&space;\left[u_{i},&space;\&space;u_{i&plus;j&plus;1}\right)" title="\bg_white N_{ij}(u) = 0 \ \ \ \ \forall u \notin \left[u_{i}, \ u_{i+j+1}\right)" />
2. <img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{ij}(u)&space;=&space;0&space;\&space;\&space;\&space;\&space;\forall&space;u&space;\&space;\&space;\&space;\text{if}&space;\&space;i&space;<&space;p-j" title="\bg_white N_{ij}(u) = 0 \ \ \ \ \forall u \ \ \ \text{if} \ i < p-j" />
3. <img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{ij}(u)&space;=&space;0&space;\&space;\&space;\&space;\&space;\forall&space;u&space;\&space;\&space;\&space;\text{if}&space;\&space;n&space;\le&space;i" title="\bg_white N_{ij}(u) = 0 \ \ \ \ \forall u \ \ \ \text{if} \ n \le i" />
4. <img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;0&space;\le&space;N_{ij}(u)&space;\le&space;1&space;\&space;\&space;\&space;\&space;\forall&space;u" title="\bg_white 0 \le N_{ij}(u) \le 1 \ \ \ \ \forall u" />
5. <img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;N_{ij}&space;=&space;0&space;\&space;\&space;\&space;\forall&space;u&space;\in&space;\left[u_{k},&space;\&space;u_{k&plus;1}\right)&space;\&space;\&space;\&space;\text{if}&space;\&space;\&space;i&space;\notin&space;\left\{k-j,&space;\&space;\cdots,&space;\&space;k\right\}" title="\bg_white N_{ij} = 0 \ \ \ \forall u \in \left[u_{k}, \ u_{k+1}\right) \ \ \ \text{if} \ \ i \notin \left\{k-j, \ \cdots, \ k\right\}" />

## Vectorial notation

Once we have the properties ```2``` and ```3```, we can organize all the ```n+j-p``` remaining functions in a vector:

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\left[N_{j}\right]&space;=&space;\left(N_{p-j,&space;j}&space;\&space;\&space;\&space;\&space;N_{p-j&plus;1,&space;j}&space;\&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\&space;N_{n-2,&space;j}&space;\&space;\&space;\&space;\&space;N_{n-1,&space;j}\right)" title="\bg_white \left[N_{j}\right] = \left(N_{p-j, j} \ \ \ \ N_{p-j+1, j} \ \ \ \ \cdots \ \ \ \ N_{n-2, j} \ \ \ \ N_{n-1, j}\right)" />
</p>

And with the property ```5```, inside a interval ```I_{k} = [u_{k}, u_{k+1})``` we have only ```j+1``` functions which are not zero. So we have the usual vector in ```I_{k}```

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\left[N_{j}\right]_{k}&space;=&space;\left(N_{k-j,&space;j}&space;\&space;\&space;\&space;\&space;N_{k-j&plus;1,j}&space;\&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\&space;N_{k-1,&space;j}&space;\&space;\&space;\&space;\&space;N_{kj}\right)" title="\bg_white \left[N_{j}\right]_{k} = \left(N_{k-j, j} \ \ \ \ N_{k-j+1,j} \ \ \ \ \cdots \ \ \ \ N_{k-1, j} \ \ \ \ N_{kj}\right)" />
</p>

## Derivative

The derivative of a ```SBF``` or degree ```j``` can be represented as a composition of lower-degree ```SBF``` like:

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\dfrac{dN_{ij}}{du}&space;=&space;N_{ij}'&space;=&space;\dfrac{j}{u_{i&plus;j}-u_{i}}&space;\cdot&space;N_{i,&space;\&space;j-1}&space;-&space;\dfrac{p}{u_{i&plus;j&plus;1}-u_{i&plus;1}}&space;\cdot&space;N_{i&plus;1,j-1}" title="\bg_white \dfrac{dN_{ij}}{du} = N_{ij}' = \dfrac{p}{u_{i+j}-u_{i}} \cdot N_{i, \ j-1} - \dfrac{j}{u_{i+j+1}-u_{i+1}} \cdot N_{i+1,j-1}" />
</p>

Using the vectorial notation we get:

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\dfrac{d}{du}&space;\left[N_{j}\right]&space;=&space;\left[N_{j}'\right]&space;=&space;j&space;\cdot&space;\left[D_{j}\right]\left[N_{j-1}\right]" title="\bg_white \dfrac{d}{du} \left[N_{j}\right] = \left[N_{j}'\right] = j \cdot \left[D_{j}\right]\left[N_{j-1}\right]" />
</p>

Where

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;\left[D_j\right]&space;=&space;\begin{bmatrix}-\Lambda_{p-j,j}&space;&&space;&&space;\cdots&space;&&space;&&space;\\\Lambda_{p-j,&space;j}&space;&&space;-\Lambda_{p-j&plus;1,j}&space;&&space;\cdots&space;&&space;&&space;\\&&space;\Lambda_{p-j&plus;1,j}&space;&&space;\ddots&space;&&space;\vdots&space;&&space;\vdots&space;\\\vdots&space;&&space;\vdots&space;&&space;\ddots&space;&&space;-\Lambda_{j&plus;n-2,j}&space;&&space;&space;\\&&space;&&space;\cdots&space;&&space;\Lambda_{j&plus;n-2,j}&space;&&space;-\Lambda_{j&plus;n-1,j}&space;\\&&space;&&space;\cdots&space;&&space;&&space;\Lambda_{j&plus;n-1,j}\end{bmatrix}_{(n&plus;j-p)&space;\times&space;(n&plus;j-p-1)}" title="\bg_white \left[D_j\right] = \begin{bmatrix}-\Lambda_{p-j,j} & & \cdots & & \\\Lambda_{p-j, j} & -\Lambda_{p-j+1,j} & \cdots & & \\& \Lambda_{p-j+1,j} & \ddots & \vdots & \vdots \\\vdots & \vdots & \ddots & -\Lambda_{j+n-2,j} & \\& & \cdots & \Lambda_{j+n-2,j} & -\Lambda_{j+n-1,j} \\& & \cdots & & \Lambda_{j+n-1,j}\end{bmatrix}_{(n+j-p) \times (n+j-p-1)}" />
</p>

For higher order, as ```[D_{j}]``` is constant, we just use the matrix multiplication


