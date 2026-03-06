# web-tasar-m

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
    $x=10;
    $y=20;
    echo $x+$y
    ?>
</body>
</html>

///////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
    $x=10;
    function deneme(){
        global $x;
        echo $x;
    }
    deneme();
    ?>
</body>
</html>

//////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
    $x=44;
    function deneme(){
        echo $GLOBALS['x'];
    }
    deneme();
    
    ?>
</body>
</html>

////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
     $metin = 'merhaba ybs';
     print($metin)
    
    ?>
</body>
</html>

/////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
     $metin = 'merhaba ybs';
     print($metin)
    
    ?>
</body>
</html>

///////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 
     $araba = array("Mercedes", "BMW", "Volvo");
     var_dump($araba);
    
    ?>
</body>
</html>

//////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 


    define("MERHABA", "YBS");
    echo MERHABA;


    ?>
</body>
</html>

/////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 


    echo strrpos("Merhaba Dunya","a");

///////////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 


    function ePostaGizle($aciklama, $karakterSayisi=50)
    {
       $sonuc = explode("@",$ePosta);
       $ilkkisim = substr($sonuc[0],0,3);
       $yildizli = str_repeat("*",strlen($sonuc[0]-3));
       return $ilkkisim . $yildizli . "@". $sonuc[1];
    }
    echo ePostaGizle("seyranhuseynov@aydin.edu.tr");

    ?>
</body>
</html>


    ?>
</body>
</html>

////////////////////////////////////////////

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php 


    function aciklamakisalt($aciklama, $karakterSayisi=50)
    {
        if(strlen($aciklama) < 50)
        {
            return $aciklama;
        }
        $kisalt = substr($aciklama,0,50);
        $sonbosluk = strrpos($kisalt," ");
        return substr($kisalt,0,$sonbosluk) . " ... ";
    }
    echo $metin = "Bir ürün katalogunda, uzun ürün açıklamalarını belli";
    echo '<br>';
    echo aciklamakisalt($metin, 50);

    ?>
</body>
</html>
