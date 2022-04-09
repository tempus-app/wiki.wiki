# Design System
The design system consists of all styles and reusable components that is part of the Tempus UI. 

## Typography
![image](https://user-images.githubusercontent.com/43392705/162583886-eca546f9-227a-4543-b8cd-0585213f05d5.png)

Fonts: 
- [Merriweather](https://fonts.google.com/specimen/Merriweather)
- [Raleway](https://fonts.google.com/specimen/Raleway)

## Color palette
The tempus color palette consists of a primary and an accent color, as well as varying shades of these hues throughout the application.

![image](https://user-images.githubusercontent.com/43392705/162584346-0571bc5a-73ff-4d37-906b-2bac50dd2cdf.png)


## Icons
We will be using the [Material UI icon library](https://mui.com/material-ui/material-icons/) throughout the application. 

## Components
Tempus components are based off of Material UI Angular components, and stylized to fit our design system. A list of all UI components and their use can be found [here.](https://github.com/tempus-app/tempus/blob/main/docs/frontend/Components.md)

## Angular Material Theme
Our theme file outlines a tempus palette (for primary and accent colors) as well as an alert palette. Read more about theming [here.](https://github.com/tempus-app/tempus/blob/main/docs/frontend/Theme.md)

#### 1. Primary: base blue color palette that makes up the majority of components  
Notable colors: 

![image](https://user-images.githubusercontent.com/43392705/154769595-ca89e39b-7c23-45a2-9dc0-ccfa7f1eb8c8.png)  
* 900 - font color  
* 800 - font color  
* 500 (default) - chip color  
* 200 - sidebar  
* 100 - search bar, cards  
* 50 - background  

#### 2. Accent: green color palette for buttons, sidebar accents
Notable colors:  

![image](https://user-images.githubusercontent.com/43392705/154770133-b30df8e7-5689-405b-9e23-4a8811052e31.png)
* 800 (default) - buttons
* 300 - footer, sidebar accents  
* 100 - available table rows

## Alerts
An alert theme can be applied to components under the CSS class `.alert-theme`. In order: primary, accent, warn  

![alert](https://user-images.githubusercontent.com/43392705/154770914-024414fe-e76b-435b-a350-c035722139aa.PNG)

