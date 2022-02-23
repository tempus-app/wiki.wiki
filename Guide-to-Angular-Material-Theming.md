## Theme
`Tempus-theme` is a custom Angular Material theme that defines color palettes and typography to be used across components.
### Palettes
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

#### 3. Warn: default Angular Material red palette for warnings

### Typography
![image](https://user-images.githubusercontent.com/43392705/154770699-d27a9acd-816a-434e-9fe4-402ce9095a0d.png)

```
$tempus-typography: mat.define-typography-config(
  $headline: $h1,
  $title: $h2,
  $subheading-2: $h3,
  $body-1: $body,
  $button: $button,
);
```

### Alerts
An alert theme can be applied to components under the CSS class `.alert-theme`. In order: primary, accent, warn  

![alert](https://user-images.githubusercontent.com/43392705/154770914-024414fe-e76b-435b-a350-c035722139aa.PNG)

## Theming Components
1. `@import 'libs/frontend-common/src/theme.scss'`
2. Import necessary Angular Material components to `app.module.ts`  

  e.g: `import { MatButtonModule } from '@angular/material/button'`  

3. For typography, specify class 'mat-typography' and all its contents will use tempus-theme typo 
``` 
  <section class="mat-typography">
    <h1>Welcome to tempus!</h1>
  </section>
```
4. For components, select palette. This will apply the default color  
`<button mat-raised-button color="primary">FILTER</button>`

