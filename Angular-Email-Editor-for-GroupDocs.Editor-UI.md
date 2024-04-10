
**Creating an Angular App for GroupDocs.Editor UI Email**

GroupDocs.Editor UI Email provides a powerful Angular component for editing email documents within your Angular applications. In this wiki article, we'll guide you through setting up a new Angular app and integrating the GroupDocs.Editor UI Email component.

### 1. Creating a New Angular App

Start by creating a new Angular app using the Angular CLI. Run the following command in your terminal:

```bash
ng new groupdocs-editor-ui-email-app
```

### 2. Installing Libraries

Install the required libraries for GroupDocs.Editor UI Email:

```bash
npm i @groupdocs/groupdocs.editor.angular.ui-email
npm i @groupdocs/groupdocs.editor.angular.ui-core
npm i angular-notifier@12.0.0
```

### 3. Adding Tailwind Configuration

Create a `tailwind.config.js` file in the root of your project with the following content:

```javascript
module.exports = {
  content: [
    "./src/**/*.{html,ts}",
    "node_modules/@groupdocs/groupdocs.editor.angular.ui-core/**/**/*.mjs",
    "node_modules/@groupdocs/groupdocs.editor.angular.ui-presentation/**/**/*.mjs",
  ],
  darkMode: 'class',
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### 4. Adding Material Theme to Styles

Add the Angular Material theme to your styles in the `angular.json` file:

```json
"styles": [
    "./node_modules/@angular/material/prebuilt-themes/indigo-pink.css",
    "src/styles.css"
]
```

### 5. Setting API URL in environment.ts

In your `environment.ts` file, specify the API URL for the GroupDocs.Editor RESTful service:

```typescript
export const environment = {
  production: false,
  apiUrl: "https://localhost:32774"
};
```
* `apiUrl`: should allow to connect to refer to the the GroupDocs.Editor RestFul Service, see how to create [official documentation](https://github.com/groupdocs-editor/GroupDocs.Editor-for-.NET-UI/wiki/GroupDocs.Editor-RESTful-for-.Net).

### 6. Modifying app.module.ts

Modify your `app.module.ts` file to import the necessary modules and specify routes:

```typescript
import { EmailEditorModule } from '@groupdocs/groupdocs.editor.angular.ui-email';
import { ApiModule } from '@groupdocs/groupdocs.editor.angular.ui-core';
import { MaterialModule } from './material.module';
import { NotifierModule } from 'angular-notifier';

@NgModule({
  declarations: [
    AppComponent,
    MainComponent,
    NewDocumentComponent,
    EmailComponent
  ],
  imports: [
    BrowserModule,
    BrowserAnimationsModule,
    RouterModule.forRoot([
      { path: '', component: MainComponent, pathMatch: 'full' },
      { path: 'email/new', component: NewDocumentComponent },
      { path: 'email/:folderName', component: EmailComponent },
    ]),
    EmailEditorModule.forRoot({ rootUrl: environment.apiUrl }),
    ApiModule.forRoot({ rootUrl: environment.apiUrl }),
    MaterialModule,
    NotifierModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```