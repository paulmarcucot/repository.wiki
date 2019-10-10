Welcome to the repository wiki!
Here's the code:
> 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    

    <!-- THIS IS BOOSTRAP CDN -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>

    <link rel="stylesheet" type="text/css" href="Bootstrap.css">
	<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
	<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
<!-- FONTAWESOME -->
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.2/css/all.css" integrity="sha384-oS3vJWv+0UjzBfQzYUhtDYW+Pj2yciDJxpsK1OYPAYjqT085Qq/1cq5FLXAZQ7Ay" crossorigin="anonymous">
<!--  ICONS -->
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.2/css/all.css" integrity="sha384-oS3vJWv+0UjzBfQzYUhtDYW+Pj2yciDJxpsK1OYPAYjqT085Qq/1cq5FLXAZQ7Ay" crossorigin="anonymous">

<!-- TO BE RESPONSIVE -->
<meta name="viewport" content="width=device-width, initial-scale=1">

	<!-- Quick CSS -->
      <style type="text/css">
      


    <title>Document1</title>



    
@media (min-width: 979px) {
    li#dropdown1:hover > div.dropdown-menu {
      display: block;
    }
  }
  
  @media (min-width: 979px) {
      button#menbutton > input#searchformnav {
          display:block;
      }
  }
  
    .dropdown-item:hover {
    color:black;
    background-color: #f4f4f4;
  
    }
  
  
    .linkss {
      color: #001942;
    }
  
  
    .linkss:hover{
      color: black;
      text-decoration: none;
     text-transform: uppercase;
    }
  
  
    .orange {
      background: orange;
      border: 1px dashed red;
      height: 50px;
    }
  
  
  .image {
    width: 100%;
    height: 250px;
    background-size: cover;
    background-position: center;
  }
  
    .img1 {
      background-image: url(https://images.unsplash.com/photo-1451976426598-a7593bd6d0b2?dpr=2&auto=format&fit=crop&w=1500&h=1000&q=80&cs=tinysrgb&crop=);
      width: 200px
      height: 200px;
    }
  
    .img2 {
      background-image: url(https://images.unsplash.com/flagged/photo-1554992369-085dc418ee00?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=500&q=60);
      width: 200px
      height: 200px;
    }
  
    .img3 {
      background-image: url(https://images.unsplash.com/photo-1555020653-d7c1a90a3951?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60);
      width: 200px
      height: 200px;
    }
  
    .img4 {
      background-image: url(https://images.unsplash.com/photo-1554996560-41f5023d85d8?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=500&q=60);
      width: 200px
      height: 200px;
    }
  
    .icn {
      padding-right: 10px;
      font-size: 35px;
    }
  
  .shadow {
    -moz-box-shadow:    3px 3px 5px 6px #ccc;
    -webkit-box-shadow: 3px 3px 5px 6px #ccc;
    box-shadow:         3px 3px 5px 6px #ccc;
  }
  
    .jumbotron{
      color: #2c3e50;
    padding-top: 72px;
    border-color: lightgray;
    border
    }
  
    .navbar{
      background: #2c3e50;
  
    }
  
    a {
      color: white;
   }
  
    a:hover { 
    color: lightgray;
    }

</style>

</head>
<body>

    
	<nav class="navbar sticky-top navbar-expand-lg">
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarTogglerDemo01" aria-controls="navbarTogglerDemo01" aria-expanded="false" aria-label="Toggle navigation">
              <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarTogglerDemo01">
              <a class="navbar-brand" href="#">Hidden brand
                  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Google_%22G%22_Logo.svg/768px-Google_%22G%22_Logo.svg.png" width="30" height="30" alt="">
              </a>
              <ul class="navbar-nav mr-auto mt-2 mt-lg-0">
                <li class="nav-item active">
                  <a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="#">Item1</a>
                </li>
          <!--       <li class="nav-item">
                  <a class="nav-link disabled" href="#" tabindex="-1" aria-disabled="true">Disabled</a>
                </li> -->
                <li class="nav-item">
                  <a class="nav-link" href="#">Item2</a>
                </li>
          
               <!--  Drop Down  -->
                 <li id="dropdown1" class="nav-item dropdown">
                  <a class="nav-link dropdown-toggle" href="#" id="navbarDropdownMenuLink" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
                    Dropdown link
                  </a>
                  <div class="dropdown-menu" aria-labelledby="navbarDropdownMenuLink">
                    <a class="dropdown-item" href="#">Action</a>
                    <a class="dropdown-item" href="#">Another action</a>
                    <a class="dropdown-item" href="#">Something else here</a>
                  </div>
                </li>
               </ul>
          
          <!-- Right Navbar Content -->
          
          
              <li class="navbar-nav  nav-item my-2 my-lg-0"> <!-- CLASA CONTROL ASPECT - navbar-nav -->
                  <a class="nav-link" href="#">Register</a>
                </li> 
               <li class="navbar-nav nav-item my-2 my-lg-0">
                  <a class="nav-link" href="#">Log-in</a>
                </li> 
          
               <!--  Search -->
              <form class="form-inline my-2 my-lg-0">
                <input id="searchformnav" class="form-control mr-sm-2" type="search" placeholder="Search" aria-label="Search">
                <button id="menbutton" class="btn btn-outline-success my-2 my-sm-0" id="HoverButton" type="submit">Search</button>
              </form>
          
            </div>
          </nav>
          
          <!-- content -->
          
          <div class="jumbotron shadow">
            <h1><i class="fas fa-images icn"></i>My favorite wallpapers</h1>
            <p>A bunch of wallpapers from <a class="linkss" href="https://unsplash.com/">unsplash.</a> </p>
        
        </div>
          
          <div class="container">
            <div class="row">
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img1"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img2"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img3"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img4"></div>
                    </div>
                  </div>
            </div>
          
            <!-- ADD MORE -->
          
            <div class="row">
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img1"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img2"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img3"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img4"></div>
                    </div>
                  </div>
            </div>
            <div class="row">
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img1"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img2"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img3"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img4"></div>
                    </div>
                  </div>
            </div>
            <div class="row">
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img1"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img2"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img3"></div>
                    </div>
                  </div>
                  <div class="col-lg-3 col-md-6 ">
                    <div class="thumbnail">
                      <div class="image img4"></div>
                    </div>
                  </div>
            </div>
          
          </div>
          

    
</body>
</html>
> 