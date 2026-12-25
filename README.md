# Employee Project

A lightweight browser-based employee registration and details application. Users can register with a name and password, log in, view their employee name, capture a photo using the device camera, draw a signature, and combine the photo with the signature.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage
- MediaDevices and `getUserMedia` Camera API
- HTML5 Canvas API

## Features

- Employee registration with password confirmation
- Employee login
- Basic credential validation
- Employee details display
- Live camera access
- Photo capture
- Mouse and touch signature drawing
- Signature clearing
- Photo and signature merging
- Responsive card-based interface

## Project Structure

```text
employeeproject/
├── README.md
├── main.html              # Employee registration page
├── login.html             # Employee login page
└── employeedetails.html   # Camera, photo, signature, and merge page
```

## How to Run

No installation or build step is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/varalakshmi9963/employeeproject.git
   cd employeeproject
   ```

2. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

3. Open `http://localhost:8000/main.html` in a browser.

4. Register an employee, log in, and open the Employee Details page.

5. Allow camera permission when prompted to capture a photo.

> Camera access works on `localhost` or HTTPS. Use an HTTPS server or `localhost` when testing the camera features.

## Application Flow

1. Open `main.html` to register an employee name and password.
2. Registration data is saved in the browser's local storage.
3. Open `login.html` and enter the registered credentials.
4. After successful login, open `employeedetails.html`.
5. Start the camera, capture a photo, sign on the canvas, and merge both images.

## Future Improvements

- Add secure backend authentication
- Store employee records in a database
- Add employee fields such as ID, department, role, email, and phone number
- Support adding, editing, deleting, and searching employee records
- Add a logout option
- Validate password strength
- Improve accessibility and mobile responsiveness
- Allow downloading or printing the merged image
- Add automated tests and deployment configuration

## Author

[varalakshmi9963](https://github.com/varalakshmi9963)
