## Concept 

* Component
  * Reuseable sets of UI functionality.
  * Consist of 3 things 
    * `app.component.ts` A component class that handles data and functionality.
    * `app.component.html` An HTML template that determines the UI. 
    * `app.component.css` Component-specific styles that define the look and feel.

## Angular CLI

```
# Create new angular app name, mac-angular
ng new mac-angular 

# Run angular app and open browser
ng serve --open 
```

## Other 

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

* Input 
  *  `@Input()` decorator indicates that the property value passes in from the component's parent
* Output 
  * `@Output() output = new EventEmitter();`
* Service 
  * Services are the place where you share data between parts of your application