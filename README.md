# Student Registration Website

## Project Overview
A simple Student Registration Website developed using HTML, CSS, and JavaScript.

## Technologies Used
- HTML5
- CSS3
- JavaScript

## Features
- Student registration form
- Full Name field
- Email field
- Mobile Number field
- Course selection
- Password field
- Basic form validation
- Registration success message

## Project Structure
```text
student_registration_complete/
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Run Locally
1. Clone the repository.
2. Open the project folder.
3. Open index.html in your browser.

## AWS EC2 Deployment
This project can be hosted on AWS EC2 using Ubuntu and Nginx.

### Deployment Commands

```bash
sudo apt update
sudo apt install nginx git -y

git clone https://github.com/ShindeShreyas/student-shreyas.git

sudo cp -r student-shreyas/student_registration_complete/. /var/www/html/

sudo chmod -R 755 /var/www/html

sudo systemctl enable nginx
sudo systemctl restart nginx
```

### Access Website
```text
http://YOUR_EC2_PUBLIC_IP
```

Configure EC2 Security Group to allow HTTP port 80.

## Author
Shreyas Shinde
