# Ex09 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="rectangle" src="img/rectangle-1.svg" />
<img class="img" src="img/rectangle-2.svg" />
<div class="text-wrapper" >SPORTS DAY EVENTS</div>
<div class="div" ></div>
<div class="text-wrapper-2" >LOGIN</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >REGISTER</div>
<div class="text-wrapper-4" >“Born to win”</div></div>

<div class="iphone-pro" ><div class="text-wrapper" >SPORTS DAY EVENTS</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-2" >CRICKET</div>
<div class="text-wrapper-3" >BATMINTON</div>
<div class="text-wrapper-4" >VOLLEYBALL</div>
<div class="text-wrapper-5" >BASKETBALL</div>
<div class="text-wrapper-6" >4X100 RELAY</div></div>

<div class="iphone-pro" ><div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >Fill the details</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Gender</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-3" >Full name<input type="text"></div>
<div class="text-wrapper-4" >Age<input type="Number"></div>
<div class="text-wrapper-5" >Register Number<input type="Number"></div>
<div class="text-wrapper-6" >Department<input type="text"></div>
<div class="text-wrapper-7" >Email ID<input type="email"></div>
<div class="text-wrapper-8" >Event to Register<input type="text"</div>
<div class="text-wrapper-9" ><button>REGISTER</button></div></div>

<div class="iphone-pro" ><img class="rectangle" src="img/rectangle-1.svg" />
<div class="text-wrapper" >THANK YOU</div>
<p class="we-are-eagerly" >We are eagerly waiting <br/>for your participation<br/>in the sports events</p>
<div class="div" ></div>
<div class="text-wrapper-2" >Contact us</div>
<div class="text-wrapper-3" >E-mail</div>
<div class="text-wrapper-4" >saveethaengineeringcollege@gmail.com</div>
<div class="text-wrapper-5" >Phone</div>
<div class="text-wrapper-6" >6369183394</div></div>
</body>
</html>
```
```
.iphone-pro {
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 435px;
  min-height: 819px;
  position: relative;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 11px;
  left: 0;
  width: 435px;
  height: 117px;
  object-fit: cover;
}

.iphone-pro .img {
  position: absolute;
  top: 176px;
  left: 121px;
  width: 193px;
  height: 194px;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 401px;
  left: 121px;
  width: 245px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #f5f5f5;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 494px;
  left: 113px;
  width: 210px;
  height: 69px;
  background:
    linear-gradient(
      0deg,
      rgba(246, 207, 249, 1) 0%,
      rgba(246, 207, 249, 1) 100%
    ),
    linear-gradient(
      0deg,
      rgba(217, 217, 217, 1) 0%,
      rgba(217, 217, 217, 1) 100%
    );
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 521px;
  left: 186px;
  width: 83px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 617px;
  left: 113px;
  width: 7px;
  height: 1px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 594px;
  left: 117px;
  width: 212px;
  height: 71px;
  background-color: #eebbf1;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 617px;
  left: 169px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 789px;
  left: 177px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}.iphone-pro {
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 316px;
  min-height: 611px;
  position: relative;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 94px;
  left: 67px;
  width: 176px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle {
  top: 204px;
  left: 61px;
  width: 182px;
  height: 44px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro .div {
  top: 277px;
  left: 60px;
  width: 183px;
  height: 44px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-2 {
  top: 350px;
  left: 59px;
  width: 181px;
  height: 48px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-3 {
  top: 421px;
  left: 59px;
  width: 185px;
  height: 46px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-4 {
  top: 490px;
  left: 59px;
  width: 191px;
  height: 45px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 214px;
  left: 86px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 294px;
  left: 86px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 362px;
  left: 86px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 432px;
  left: 84px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 506px;
  left: 82px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}.iphone-pro {
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 412px;
  min-height: 764px;
  position: relative;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 66px;
  left: 52px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #7ef70dc4;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 103px;
  left: 51px;
  font-family: "Inter-Light", Helvetica;
  font-weight: 300;
  color: #ffffff;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 141px;
  left: 31px;
  width: 292px;
  height: 36px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 197px;
  left: 31px;
  width: 296px;
  height: 36px;
  background-color: #d9d9d9;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 206px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 253px;
  left: 31px;
  width: 301px;
  height: 39px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-4 {
  position: absolute;
  top: 312px;
  left: 31px;
  width: 301px;
  height: 39px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-5 {
  position: absolute;
  top: 446px;
  left: 39px;
  width: 304px;
  height: 32px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-6 {
  position: absolute;
  top: 498px;
  left: 37px;
  width: 306px;
  height: 35px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-7 {
  position: absolute;
  top: 553px;
  left: 38px;
  width: 306px;
  height: 38px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-8 {
  position: absolute;
  top: 658px;
  left: 145px;
  width: 199px;
  height: 61px;
  background:
    linear-gradient(
      0deg,
      rgba(228, 101, 253, 0.51) 0%,
      rgba(228, 101, 253, 0.51) 100%
    ),
    linear-gradient(
      0deg,
      rgba(217, 217, 217, 1) 0%,
      rgba(217, 217, 217, 1) 100%
    );
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 150px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 264px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 326px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 453px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-7 {
  position: absolute;
  top: 507px;
  left: 65px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-8 {
  position: absolute;
  top: 567px;
  left: 64px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-9 {
  position: absolute;
  top: 670px;
  left: 167px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}.iphone-pro {
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 430px;
  min-height: 828px;
  position: relative;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 23px;
  left: 20px;
  width: 394px;
  height: 93px;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 235px;
  left: 118px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .we-are-eagerly {
  position: absolute;
  top: 361px;
  left: calc(50.00% - 112px);
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 709px;
  left: 13px;
  width: 401px;
  height: 119px;
  background:
    linear-gradient(
      0deg,
      rgba(218, 99, 233, 0.2) 0%,
      rgba(218, 99, 233, 0.2) 100%
    ),
    linear-gradient(
      0deg,
      rgba(217, 217, 217, 1) 0%,
      rgba(217, 217, 217, 1) 100%
    );
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 677px;
  left: 164px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #e60c0ce6;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 709px;
  left: 172px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 742px;
  left: 59px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 769px;
  left: 173px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 801px;
  left: 150px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-11 190520.png>)
![alt text](<Screenshot 2026-12-11 190531.png>)
![alt text](<Screenshot 2026-12-11 190546.png>)
![alt text](<Screenshot 2026-12-11 190600.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
