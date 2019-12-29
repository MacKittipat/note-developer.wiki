* *ngFor
```
<div *ngFor="let product of products">
</div>
```
* *ngIf
```
<p *ngIf="product.description">
</p>
```
* Interpolation `{{ }}`
* Property binding `[ ]`
* Event binding `( )`
* Component
  * Reuseable sets of UI functionality.
  * Consist of 3 things 
    * A component class that handles data and functionality.
    * An HTML template that determines the UI. 
    * Component-specific styles that define the look and feel.
* Input 
  *  `@Input()` decorator indicates that the property value passes in from the component's parent
* Output 
  * `@Output() output = new EventEmitter();`
* Service 
  * Services are the place where you share data between parts of your application

## Angular CLI

```
# Create new angular app name, mac-angular
ng new mac-angular 

# Run angular app and open browser
ng serve --open 
```