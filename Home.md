<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        .container
        {
            text-align: center;
            padding: 50px;
            border-radius: 8px;
        }
        #in
        {
       border-radius: 80px;
       border-color: wheat;
       box-shadow: #3c4043;
        }
        #png
        {
            size-adjust: auto;
        }
        .cont 
        {
           
        border: 1px;
        background-color: #f8f9fa;
        border: 1px solid #f8f9fa;
        border-radius: 5px;
        color: #3c4043;
        font-family: arial, sans-serif;
        font-size: 14px;
        margin: 16px 4px;
         padding: 0px 16px;
        line-height: 27px;
        height: 36px;
        min-width: 54px;
        text-align: center;
        cursor: pointer;
        user-select: none;
        }
        .cont:hover
        {
           border-color: #3c4043;
           
        }
        #in:hover
        {
            box-shadow: #3c4043;
        }
        #img:hover
        {
            color: black;
        }
       
        #copy
        {
            text-align: center;
            background-color: azure;
           margin-bottom: 300px;
          bottom: auto;
        }
        .w5
        {
            margin: 10px 0;
    clear: both;
    border-top: 1px solid #ebebeb;
        }
        
        

      

    </style>
</head>
<body>
     <div style="text-align: right;">
        <span><a href="https://www.google.com/search" style="text-decoration: none; color: #5e5e5e; margin-left: 10px;" >!!Images</a></span> <span><a href="https://www.google.com/search" style="text-decoration: none; color: #5e5e5e; margin-left: 10px;"> Gmail</a></span> <span><a href="advance search.html" style="text-decoration: none; color: #5e5e5e; margin-left: 10px;" >Advance Search</a></span>
    </div>
   
    <div class="container">
        <form action="https://www.google.com/search">
            <div id="png">
                <img src="Google.png" alt="Google" style="padding: 5px;">
            </div id="sbar" style="width: 40px">
            <input id="in" type="text" name="q" style="width: 550px; height: 40px; border: 1px solid black; ">
            <div>

            </div>
           <div>
            <input class="cont" type="submit" name="Search" id="sub" value="Google Search">
            <input class="cont" type="submit" name="I'm Feeling Lucky" id="luc" value="I'm Feeling Lucky">
        </div>
    </div>
    
    <div>
        <label for="" style="position: absolute; bottom: 0px; text-align: center;">copyright (a) Google</label>

    </div>
</body>
</html>

