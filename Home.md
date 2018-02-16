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
`$http.get('https://kgsearch.googleapis.com/v1/entities:search?query='+search+'&key=AIzaSyAqONT2LiHX1QcM87Ff7bbNhsDZNJLruXU&limit=1&indent=True').success(function(data){
                console.log(data);
                personname=data.itemListElement[0].result.name;
                description=data.itemListElement[0].result.description;
                console.log(description);
                imageUrl=data.itemListElement[0].result.image.contentUrl;
                console.log(imageUrl);
                $scope.showresults = {
                    html: "<br><div class=\"well\"><strong>Name:</strong>" + personname+"<br> <strong>Description:</strong>"+description+"<br><br><img src=\""+imageUrl+"\"></div>"
                }`

Screen shot:

-- A mashup home page which show details of a person on entering his name.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Home%20Page.PNG)

-- Here we are able to show details of the person.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/showdetails.PNG)

-- We also got image of the person whose name is searched.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/showpictures.PNG)


3. Contact Page :

Snippet:(Contact Info of one person)
`<div class="media">
                <div class="media-left">
                    <img src="bhavesh.jpg" class="media-object" style="width:120px">
                </div>
                <div class="media-body">
                    <h4 class="media-heading">Venkata Bhavesh Polareddy<small><i> Team Member</i></small></h4>
                    <p><b>MailId:<span class="glyphicon glyphicon-envelope"></span></b> vp5dt@mail.umkc.edu</br> <b>Contact No:<span class="glyphicon glyphicon-earphone"></span></b> +186666666612</p>
                </div>`

Screen shot:

We are displaying all the team members details.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/ContactInfo.PNG)

4. Project Info:

Snippet:
`   <div class="carousel-inner">
            <div class="item active">
                <img src="heatmap.jpg" alt="heatMap" style="width:100%;">
            </div>

            <div class="item">
                <img src="location.jpg" alt="Chicago" style="width:100%;">
            </div>

            <div class="item">
                <img src="arperson.png" alt="New york" style="width:100%;">
            </div>
        </div>
`

Screen shot:

Here we mentioned all the details regarding our project.

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Project%20Info.PNG)

![](https://github.com/sunnyvineethreddy/CS5551_The-Mavericks_labassignment2/blob/master/Documentation/Project%20Info.PNG)









