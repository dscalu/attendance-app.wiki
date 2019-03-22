## Learning Outcome
 - 
## Step 1: create route constants
```
const routes: Routes = [
  {path: '', component: LoginComponent},
  {path: 'login', component: LoginComponent},
  {path: 'home', component: HomepageComponent, canActivate: [AuthenticationGuard]},
  {path: '**', component: NotFoundComponent}
];
```