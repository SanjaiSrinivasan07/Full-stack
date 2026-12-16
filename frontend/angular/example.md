# Angular – Basic Code Examples

These are reference examples for future practice after setting up Angular.

## 1. Basic Component

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-welcome',
  standalone: true,
  template: `
    <h1>Welcome to Angular!</h1>
  `
})
export class WelcomeComponent {
}
```

## 2. Interpolation

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-student',
  standalone: true,
  template: `
    <h2>Student Name: {{ studentName }}</h2>
  `
})
export class StudentComponent {
    studentName = "Sanjai";
}
```

## 3. Event Binding

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-button',
  standalone: true,
  template: `
    <button (click)="showMessage()">Click Me</button>
  `
})
export class ButtonComponent {
    showMessage() {
        alert("Welcome to Angular!");
    }
}
```

## Expected Learning
- Create Angular components.
- Display data using interpolation.
- Handle events.
- Understand TypeScript.