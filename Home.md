Welcome to the LABSSON8-CODES wiki!

# ****Motor Control Using L293D and Motor Driver L298N****
```
int motctrl = 9;       //into ENA pin9
int motdir = 8;        //in1 pin8
int motrot = 7;        //in2 pin7
int potpin = A0;       // reads the new resistance
int dt = 2000;

void setup() {
  // Set all the motor control pins to outputs
  pinMode(motctrl, OUTPUT);
  pinMode(motdir, OUTPUT);
  pinMode(motrot, OUTPUT);
  pinMode(A0, INPUT);
}

void speedCtrl() {
  digitalWrite(motdir, LOW);
  digitalWrite(motrot, HIGH);
}

void dirCtrl() {
  analogWrite(motctrl, 255);    //max speed

  digitalWrite(motdir, HIGH);
  digitalWrite(motrot, LOW);
  delay(dt);
  
  digitalWrite(motdir, LOW);
  digitalWrite(motrot, HIGH);
  delay(dt);
  
}

void loop() {
  dirCtrl();
  delay(2000);
  
  speedCtrl();
  delay(2000);
}
```

# ****Motor Control Using Motor Driver L298N and Potentiometer****
```
int motctrl = 9;       //into ENA pin9
int motdir = 8;        //in1 pin8
int motrot = 7;        //in2 pin7
int potpin = A0;       // reads the new resistance
int potval;
int potvalspeed;
int speed;
int rotation;
int dt = 500;

void setup() {
  // Set all the motor control pins to outputs
  pinMode(motctrl, OUTPUT);
  pinMode(motdir, OUTPUT);
  pinMode(motrot, OUTPUT);
  pinMode(A0, INPUT);
}

void loop(){
  potval = analogRead(potpin);
  potvalspeed = 1203 - potval;

  if(potval > 500){
    speed = map(potval, 0, 1023, 0, 255);

    digitalWrite(motdir, HIGH);
    digitalWrite(motrot, LOW);

    analogWrite(motctrl, speed);
    delay(dt);
  }

  if(potval <= 500){
    speed = map(rotation, 0, 1023, 0, 255);

    digitalWrite(motdir, LOW);
    digitalWrite(motrot, HIGH);

    analogWrite(motctrl, speed);
    delay(dt);
  }
}
```