# Local Passport Website

## How to Test with Browser

### 1. Run the Project
- Start the server by running:  `node app.js`
- Ensure MongoDB is running locally (e.g., mongodb://localhost:27017).
- Open browser and navigate to: http://localhost:3000

### 2. Register
- **URL:** http://localhost:3000/register
- **Steps:**
  - Open browser and go to http://localhost:3000/register.
  - Fill in the form with: username="admin", password="123456".
  - Click the "Register" submit button.
- **Result:** Check if the page redirects to http://localhost:3000/login after successful registration.
- **Screenshot:** ![Register](public/results/register.png)


### 3. Login
- **URL:** http://localhost:3000/login
- **Steps:**
  - After registration, stay on the redirected page http://localhost:3000/login.
  - Enter username="admin" and password="123456".
  - Click the "Login" submit button.
- **Result:** Check if the page redirects to the profile page (e.g., http://localhost:3000/profile).
- **Screenshot:** ![Login](public/results/login.png)
- **MongoDB Check:** View session data for user "admin" in MongoDB Compass (e.g., sessions collection).
- **Screenshot:** ![Login_MongoDB](public/results/check_in_db.png)

### 4. Logout
- **URL:** http://localhost:3000/logout
- **Steps:**
  - After logging in, navigate to http://localhost:3000/logout or click the "Logout" link/button on the profile page.
- **Result:** Check if the page redirects to http://localhost:3000/login.
- **Screenshot:** ![Logout](public/results/logout.png)
