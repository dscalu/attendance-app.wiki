## Overview
We will look at two major ways to add common javascript libraries to an angular project

## Learning Objectives  
 - Understand how to add and use dependencies in a project
 - Understand how to import modules as project dependencies
 - Understand how to link external libraries in the index.html

## The package.json is organized into two groups of packages:

 - Dependencies: are essential to running applications.
 - DevDependencies: are only necessary to develop applications.

> The Angular Framework, Angular CLI, and components used by Angular applications are packaged as npm packages and distributed via the npm registry.

> You can download and install these npm packages by using the npm CLI client, which is installed with and runs as a Node.js® application. By default, the Angular CLI uses the npm client.



## Adding a bootstrap framework to your project.
Option 1: Installing bootstrap and jquery via npm and add adding scripts and styles to angular.json.

Option 2: Importing bootstrap style and script files in src/index.html. You can use a bootstrap CDN.
as demonstrated here https://getbootstrap.com/docs/4.0/getting-started/introduction/#quick-start

We will go with option 1 for this app
`npm install bootstrap`

This will install bootstrap jquery and popper in your local project's node_modules
add ` "node_modules/bootstrap/dist/css/bootstrap.min.css"` to you angular.json > projects > attendanceapp > architect > build > styles

## Import Formsmodules as dependencies from the angular framework
```
FormsModule
```

## Import external modules
https://www.npmjs.com/package/angularx-qrcode
```
npm install angularx-qrcode --save
```

## Template
```
<div class="container m-5">
  <div>
    <div *ngIf="!isGenerated">
      <form>
        <div class="form-group">
          <label for="facilitatorName">Facilitator Name</label>
          <input type="text" [(ngModel)]="sessionDetail.facilitatorName" name="facilitatorName" class="form-control" id="facilitatorName" placeholder="Enter your Name">
        </div>
        <div class="form-group">
          <label for="sessionName">Session Name</label>
          <input [(ngModel)]="sessionDetail.sessionName" type="text" name="facilitatorName" class="form-control" id="sessionName" placeholder="Enter the Session's Name">
        </div>
        <div class="form-group">
          <label for="qrCodeExpiration">Expiration Date</label>
          <input type="text" [(ngModel)]="sessionDetail.qrCodeExpiration" class="form-control" id="qrCodeExpiration" name="qrCodeExpiration" placeholder="Enter Expiration Date">
        </div>
        <p>{{sessionDetail.qrCodeId}}</p>

        <button type="button" (click)="generateQRCode()" class="btn btn-primary">Generate QR Code</button>
      </form>
    </div>
    <div *ngIf="isGenerated">
      <div >
        <div class="row" >
          <div  class="col" ></div>
          <div  class="col" >
            <countdown [config]="{leftTime: timeLeft}"
                       (start)="onStart()"
                       (finished)="onFinished()"
                       (notify)="onNotify($event)">Check-in QR Code expires in: $!m!:$!s!</countdown>
            <br>
            <div class="row">
              <button (click)="onPause()" class="btn btn-link btn-sm col">pause</button>
              <button (click)="onResume()" class="btn btn-link btn-sm col">resume</button>
              <button (click)="onStop()" class="btn btn-link btn-sm col">stop</button>
              <button (click)="onRestart()" class="btn btn-link btn-sm col">restart</button>
              <br>
            </div>
          </div>
          <div  class="col" ></div>
        </div>
        <qrcode class="d-flex justify-content-center" [qrdata]="sessionDetail.qrCodeId" [size]="400" [level]="'M'"></qrcode>
      </div>
    </div>
  </div>
</div>
```

## Using the QR code in your homepage
```
export class HomepageComponent implements OnInit {

  isGenerated = false;
  sessionDetail: SessionDetail = new SessionDetail();
  @ViewChild(CountdownComponent) counter: CountdownComponent;
  timeLeft;
  user;
  constructor(private auth: AuthenticationService, private spreadsheetService: SpreadsheetService, private restService: RestService) {
  }

  ngOnInit(): void {
    this.user = this.auth.user;
  }

  exportToSpreadsheet() {
    this.restService.getAttendance('test').subscribe((response) => {
      this.spreadsheetService.exportAsExcelFile(response, 'test');
    });
  }

  generateQRCode() {
    this.sessionDetail.qrCodeId = Md5.hashStr(`${this.sessionDetail.facilitatorName}-${this.sessionDetail.sessionName}-${this.sessionDetail.qrCodeExpiration}`).toString();
    console.log(this.sessionDetail.qrCodeId);
    this.isGenerated = true;
    const tmp = this.sessionDetail.qrCodeExpiration.split(':');
    this.timeLeft = (parseInt(tmp[0]) * 3600) + (parseInt(tmp[1]) * 60) + (parseInt(tmp[2]));
  }

  onStart() {

  }

  onResume() {
    this.counter.resume();
  }

  onStop() {
    this.isGenerated = false;
    this.counter.stop();
  }

  onRestart() {
    this.counter.restart();
  }

  onPause() {
    this.counter.pause();
  }

  onNotify(event) {

  }

  onFinished() {
    this.isGenerated = false;

  }
```