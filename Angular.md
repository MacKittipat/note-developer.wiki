## Concept 

* Component
  * Reuseable sets of UI functionality.
  * Consist of 3 things 
    * `heroes.component.ts` A component class that handles data and functionality.
    * `heroes.component.html` An HTML template that determines the UI. 
    * `heroes.component.css` Component-specific styles that define the look and feel.

```ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-heroes',
  templateUrl: './heroes.component.html',
  styleUrls: ['./heroes.component.css']
})
export class HeroesComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

}
```

* Service 

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class MessageService {

  messages: string[] = [];

  constructor() { }

  add(message: string) {
    this.messages.push(message);
  }

  clear() {
    this.messages = [];
  }
}

```

## Angular CLI

```
# Create new angular app name
ng new {APP_NAME}

# Run angular app and open browser
ng serve --open 

# Generate component 
ng generate component {COMPONENT_NAME}

# Generate service 
ng generate service {SERVICE_NAME}
```

## Other 

* Repeater directive `*ngFor` 
```
<div *ngFor="let product of products">
</div>
```
* `*ngIf`
```
<p *ngIf="product.description">
</p>
```
* Interpolation binding `{{ }}`
* Property binding `[ ]`
* Event binding `( )`
* Pipe operator `|`,  used for format strings, currency amounts, dates and other display data
* Two-way data binding `[(ngModel)]`
* Input 
  *  `@Input()` decorator indicates that the property value passes in from the component's parent
* Output 
  * `@Output() output = new EventEmitter();`
* Service 
  * Services are the place where you share data between parts of your application