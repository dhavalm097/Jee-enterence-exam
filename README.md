<!DOCTYPE html>
<html>
  <head>
    <title>Registration Form</title>
  </head>
  <body>

    <h2>Jee (Joint Entrance Examination)</h2>
    
    <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxATEhUTEhISEhUVGBgWFhUXFRYXGRcYGBUWGhgXGBUYHSggGBwxGxgVIzEiJiorLi4vGB8zODMsNygtLisBCgoKDg0OGxAQGy0lICU3LS8tLTArNzYvNy81MDAtMC8tKy0tLS0tNzctNTcvMC0tKzctLTU3LS0vLTctNy04K//AABEIALQBGQMBIgACEQEDEQH/xAAcAAEAAQUBAQAAAAAAAAAAAAAABgEDBAUHAgj/xABHEAABAwIEAgYHAwkHAwUAAAABAAIDBBEFEiExBkETFCJRYXEHUlSBkZTjIzJCCDNicnOhsrPBFRYkgqKx0YOS8CY0NUNj/8QAGgEBAAMBAQEAAAAAAAAAAAAAAAECBAMFBv/EAC8RAQACAgADBQYGAwAAAAAAAAABAgMREyExBBIiQVEUMmGBkfAFFXGxweFCUtH/2gAMAwEAAhEDEQA/AO4oiICIiAiIgIiICIiAiIgIiICKl1RzwNyAg9IsR2J040M0QPjI3/lXoqhjvuua7yIP+yI3C6ipdVRIiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiookLrDxHE44WgvOpNmtaC57z6rGjVxVrF8R6IANbnlecscd7Zj3k8mjcnkPcFgNhbTtdUTEyzEWc8DYb9HGPwMHj5kqtraRG5nULjuuTbuFKzkG5Xy+8m7Ge7N5rDraaiaDntUSWOVskjpS4gE2y3IHuCxpq6WYOaXhlzlsw3EbgewXPGr2O2JFrHRZD8Ocy0j5Y4SHMcG6ZbMFrXsLXBfsPxLhN5nm0R2etZ8c8/RYpa6lAGejaAWh4LIBbKSADZwBtcrIdHhxPahbC7vyGJ3f95lv91jw6wWBrpWF7W5GvsTZodmAsrhpYJZxJDOy51tmNw4uBc5o01sLa33KpGSJ5RMfV1tgx/6zHybDqEzO1T1DiLaRzfaMPk/74+J8lepcZGcRTMMMp2BN2Sd/RybO8jY+C845UlrMgdkLwbv5RsA7byfAbeJC1OHz072mJ4b0TyGsubtLxfUHZrjYOsNiRrddoyanmuxRgma96qWtK9LRUNS+CRsEzi9rtIZjuf/zkPr9x/EB3jXdgrrE7c4nb0iIrJEREBERAREQEREBERAREQEREBERAREQEREBERAXh7wASdANSV7Wm4peeg6MXvM9kOm9pHAPI/wAmZRKJnUbYdBO0h9dLs4fZDm2G/ZAHrONne9o5LMosWjl7DhkeRcxutqCPwkaOG+y1GLySNlZGTZgJewRhpsGtPRscx1h+F3PkNlcirBHTOmDGNzAdG4NylxcNCWkm1rnnyKyWv1mekNdMGqx6z0WsbxaGmtFAxjXMGUGwswH8I8fBRCsrHOdmc4vN7OubkaK3VTDUO7RO4N9b7621KsxtaAXuIsLW1vzsOV73IHwXnzbiRxMm9eUer0e7w7cLHMTPWbecKOqCS0gagHTzBt7tFdZU3cNbDl3kn+mhWxGHVQLG9Xd22SOy9i/Zy5RmDsrfK/Na+RgINrtLSQRbUOFwWuA3I8CqzOPURauuWon02trJHipeLecx665fwkOE8ROZ9nKekjtYjdzQe4/0W0xamsGujddr2kAgAkDQsjY0AnXW9rHmTpZQemeGi3M~" alt="JEE Exam" />
    
    <p>JEE (Joint Entrance Examination) is a national-level entrance exam in India for admission to undergraduate engineering and architecture programs, particularly in prestigious institutions like IITs, NITs, and other top engineering colleges. It consists of two stages: JEE Main (a screening exam) and JEE Advanced (for IIT admissions).</p>

    <h2>Registration form</h2>
  
    <form>
      <label for="firstname">Enter your first name:</label><br />
      <input type="text" name="firstname" id="firstname" placeholder="Enter your first name"><br /><br />
  
      <label for="lastname">Enter your last name:</label><br />
      <input type="text" name="lastname" id="lastname" placeholder="Enter your last name"><br /><br />
  
      <label for="password">Enter your password:</label><br />
      <input type="password" name="password" id="password" placeholder="Password should be 6 digits"><br /><br />
  
      <label for="confirm">Re-enter your password:</label><br />
      <input type="password" name="confirm" id="confirm" placeholder="Confirm it"><br /><br />
  
      <label for="email">Enter your email:</label><br />
      <input type="email" name="email" id="email" placeholder="example@email.com"><br /><br />
  
      <label for="mobile">Enter your mobile:</label><br />
      <input type="tel" name="mobile" id="mobile" placeholder="Enter mobile number"><br /><br />
      
      <label for="address">Enter your address:</label><br />
      <textarea name="address" id="address" rows="4" cols="30" placeholder="Enter full address"></textarea><br /><br />
  
      <label>Select your gender:</label><br />
      <input type="radio" name="gender" id="male" value="male"> <label for="male">Male</label>
      <input type="radio" name="gender" id="female" value="female"> <label for="female">Female</label><br /><br />
  
      <label>Select sports you love:</label><br />
      <input type="checkbox" name="sports" id="cricket" value="cricket"> <label for="cricket">Cricket</label><br />
      <input type="checkbox" name="sports" id="football" value="football"> <label for="football">Football</label><br />
      <input type="checkbox" name="sports" id="hockey" value="hockey"> <label for="hockey">Hockey</label><br /><br />
  
      <label for="dob">Select your Date of Birth:</label><br />
      <input type="date" name="dob" id="dob"><br /><br />
  
      <label for="country">Select your country:</label><br />
      <select name="country" id="country">
        <option value="">... Select your country ...</option>
        <option value="India">India</option>
        <option value="Afghanistan">Afghanistan</option>
        <option value="France">France</option>
      </select><br /><br />
  
      <label for="fileupload">Upload image:</label><br />
      <input type="file" name="fileupload" id="fileupload"><br /><br />
  
      <input type="submit" name="submit" id="submit" value="Register">
      <input type="reset" name="reset" id="reset" value="Reset">
    </form>
  
  </body>
</html>

