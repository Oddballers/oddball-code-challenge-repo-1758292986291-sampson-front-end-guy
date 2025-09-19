# oddball-code-challenge-repo-1758292986291-sampson-front-end-guy

# Coding Challenge

## Problem Description
Hello Bryce! In this coding challenge for the front end guy position, you will be tasked with creating a simple Angular application that integrates with Firebase. This challenge is designed to test your skills at a junior level.

## Requirements
- Build a simple Angular application that allows users to add, view, and delete items from a list.
- The application should use Firebase as the backend to store the list items.
- Implement a form for adding new items to the list.
- Display the list of items retrieved from Firebase.
- Allow users to delete items from the list.

## Technical Specifications  
- Use Angular version 12 or later.
- Use Firebase for data storage and retrieval.
- The application should be responsive and work on mobile devices.
- You have 90 minutes to complete this challenge.

## Starter Files

### File 1: app.module.ts
```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { AngularFireModule } from '@angular/fire';
import { AngularFireDatabaseModule } from '@angular/fire/database';
import { AppComponent } from './app.component';
import { environment } from '../environments/environment';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    AngularFireModule.initializeApp(environment.firebaseConfig),
    AngularFireDatabaseModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### File 2: app.component.ts  
```typescript
import { Component, OnInit } from '@angular/core';
import { AngularFireDatabase } from '@angular/fire/database';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  items: string[] = [];
  newItem: string = '';

  constructor(private db: AngularFireDatabase) { }

  ngOnInit() {
    this.db.list<string>('items').valueChanges().subscribe(data => {
      this.items = data;
    });
  }

  addItem() {
    this.db.list('items').push(this.newItem);
    this.newItem = '';
  }

  deleteItem(item: string) {
    this.db.list('items').remove(item);
  }
}
```

### File 3: app.component.html
```html
<div class="container">
  <h1>Item List</h1>
  <input [(ngModel)]="newItem" placeholder="Add new item" />
  <button (click)="addItem()">Add</button>
  
  <ul>
    <li *ngFor="let item of items">
      {{ item }} <button (click)="deleteItem(item)">Delete</button>
    </li>
  </ul>
</div>
```

## Sample Data (if applicable)
- Firebase data structure: 
  - items (node)
    - item1: "Apple"
    - item2: "Banana"
    - item3: "Carrot"

## Evaluation Criteria
- Code correctness and functionality.
- Use of Angular features and best practices.
- Proper integration with Firebase.
- Code readability and maintainability.

## Submission Instructions
- Please submit your completed application as a ZIP file containing the Angular project.
- Ensure that all necessary files are included, and the project is runnable with `ng serve`.

Good luck, Bryce! We look forward to seeing your work for the front end guy position.