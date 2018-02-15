# Welcome to the CS5551_The-Mavericks_labassignment1 wiki!

> Name: Venkata Bhavesh Reddy Polareddy

> ClassId: 28

>Technical Partner Name: Vineeth reddy Kottam

>Technical Partner ClassId: 15

> LabId : 7-1

> Professor : Yung Yung Lee

> [GitHub](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2)

> Contributors: Venkata Bhavesh Polareddy, Vineeth Reddy Kottam

### Task-1 : - Login and Register pages

**a.Registering a user:**

code snippet:
`function store() {
            var name = document.getElementById('name');
            var pw = document.getElementById('pw');
            localStorage.setItem('name', name.value);
            localStorage.setItem('pw', pw.value);
        }`
 screenshot:
Register Page with username and password fields.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Register%20Page.PNG)

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Registered%20user.PNG)

**b.Login Page:**

code snippet:
`if(userName.value !== storedName || userPw.value !== storedPw) {
                $('.err_login').removeClass("hide");
            }
            else {
               // $(".g-signin2").css("display","none");
               // $(".mypage").css("display","none")
                $(".data").css("display","block");
            }`
Screen shot:

--On entering invalid credentials we get alert that credentials are wrong.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Invalid%20Login.PNG)

-- On entering correct credentials we redirect to home page.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Success%20Login.PNG)

2. Home Page:

Snippet:


Screen shot:

-- A mashup home page which show details of a person on entering his name.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Home%20Page.PNG)

-- Here we are able to show details of the person.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/showdetails.PNG)

-- We also got image of the person whose name is searched.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/showpictures.PNG)


3. Contact Page :

Snippet:


Screen shot:

We are displaying all the team members details.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/ContactInfo.PNG)

4. Project Info:

Snippet:


Screen shot:

Here we mentioned all the details regarding our project.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Project%20Info.PNG)

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Project%20Info.PNG)









