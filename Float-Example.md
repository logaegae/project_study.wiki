# Float Example 1
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>float</title>
    <style>
        .a{float:left; background-color: #00F;}
        .box{
            width: 200px;
            height: 200px;
            border: 1px #F00 solid;
            }
        .b{
            background-color: #CCC; margin-left: 210px; width : 200px; height: 200px; 
            overflow: hidden; argin-left:0px;}
        .wrap{max-width :921px}
    </style>
</head>
<body>
    <!-- float 공중에 뜸. 윗 순서에는 영향을 못주고 밑 순서는 float된 자리로 들어간다.
         뒷 순서의 컨텐츠는 float가 선언된 엘리먼트를 피해간다-->
    <div class="wrap">


        <div class="box a"><!--클래스를 2개 줄때는 띄어쓰기한다 -->

        </div>
        <div class="box b">
            (서울=연합뉴스) 김연숙 기자 = 중국 통신장비 회사인 화웨이가 삼성전자를 상대로 
            특허권 침해 소송을 제기한 가운데 삼성전자가 맞소송 등 적극적인 대응을 시사했다.
            안승호 삼성전자 지식재산권(IP)센터장(부사장)은 25일 삼성 서초사옥에서 기자들과
             만나 화웨이에 대한 대응방안과 관련한 질문에 "맞소송이든 해야겠죠. 그쪽(화웨이)
             에서 그렇게 나오면 가만히 있을 수는 없겠고…"라고 말했다.
            안 부사장이 이끄는 IP센터는 삼성전자의 전사적인 특허관리를 담당한다.
            그는 국가지식재산위원회 민간위원, 한국지식재산협회(KINPA), 한국특허정보원 
            비상임이사 등도 맡고 있다.
        </div>

    </div>
</body>
</html>
```

# Float Example 2
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>float2</title>
    <style media="screen">
        *{margin :0; padding:0;float:left;}
        /*다 같이 뜨면 부모의 영역은 콘텐츠가 float되도 유지된다*/
        ul{list-style: none;}
        /*ul의 말머리 삭제*/
        .menu{border:1px #00F solid;  height : auto;}
        .menu li{border:1px #0F0 solid;}

    </style>
</head>
<body>
    <div class="menu">
        <ul>
            <li><a href="#">menu1</a></li>
            <li><a href="#">menu2</a></li>
            <li><a href="#">menu3</a></li>
            <li><a href="#">menu4</a></li>
            <li><a href="#">menu5</a></li>
        </ul>
    </div>
</body>
</html>
```

# Float Example 3
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style media="screen">
        .section1{border : 1px #00F solid; overflow: hidden;}
        /*overflow:hidden이나 auto로 크기를 잡기보다 height값을 계산해 넣는 것이 안전*/
        .section2{border : 4px #F00 solid;margin-top: 320px;}
        /*marigin으로 레이아웃을 정리하다보면 안드로메다행*/
        .box1{width:49%; height: 300px; border : 1px #0F0 solid; float: left;}
        .box2{width:49%; height: 300px; border : 1px #0F0 solid; float: right;}
    </style>
</head>
<body>

    <div class="section1">
        <div class="box1">
            box1
        </div>
        <div class="box2">
            box2
        </div>
    </div>
    <div class="section2">
        아무거나텍스트를 집어넣어봄
    </div>
</body>
</html>
```

# Layout Example 1
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style>
        div{border: 1px #F00 solid; height: 80px;}
        .left{width:100px; float:left;}
        .right{width:100px;float:right;}
        .center{margin:0 110px;}
    </style>
</head>
<body>
    <div class="left">
L
    </div>
    <div class="right">
R
    </div>
    <div class="center">
C
    </div>

</body>
</html>
```

# Layout Example 2

```
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style type="text/css">
        div{border: 1px #F00 solid;}
        .top{height:80px; margin-bottom:10px;}
        .left{width:200px; height:400px; float:left;}
        .right{width:200px; height:400px;float:right;}
        .contents{height:400px; margin-left:210px; margin-right:210px;}
        .footer{height:80px; margin-top:10px;}
    </style>
</head>
<body>
    <div class="top">top</div>
    <div class="left">left</div>
    <div class="right">right</div>
    <div class="contents">contents</div>
    <div class="footer">footer</div>
</body>
</html>
```