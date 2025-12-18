<!DOCTYPE html>
<html lang="uz">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS 7</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 30px 0;
            font-family: Arial, Helvetica, sans-serif;
            background-image: url(abstract-backgrond-with-soft-gradient-color-and-dynamic-shadow-background-for-wallpaper-eps-10-vector.jpg );
        }

        .container {
            display: flex;
            justify-content: center;
            gap: 50px;
        }

        .card {
            width: 300px;
            padding: 22px;
            border-radius: 14px;
            background: white;
            box-shadow: 0 10px 25px rgb(0, 0, 0, 0.08);
            text-align: center;
            transition: 0.3s;
        }

        .card :hover {
            transform: translateY(-6px);
        }

        .badge {
            display: inline-block;
            padding: 6px 14px;
            font-size: 12px;
            border-radius: 20px;
            margin-bottom: 12px;
            color: aliceblue;
        }

        .popular {
            background: rgb(255, 1, 1);
        }

        .new {
            background: rgb(0, 255, 51);
        }

        .title {
            font-size: 22px;
            font-weight: bold;
            margin-bottom: 10px;
            color: black;
        }

        .text {
            font-size: 14px;
            color: rgb(57, 58, 58);
            margin-bottom: 18px;
            line-height: 1.6;
        }

        .btn {
            display: inline-block;
            padding: 10px 20px;
            border-radius: 8px;
            background: rgb(30, 0, 255);
            color: white;
            text-decoration: none;
            transition: 0.3s;
        }

        .btn :hover {
            background: rgb(14, 14, 187);
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="card">
            <div class="badge popular">🔥 Ommabop</div>
            <div class="title">Grafik Dizayn</div>
            <div class="text">
                Photoshop va Illustrator yordamida dizaynlar tayorlash.
            </div>
            <a href="#" class="btn"> Ro'yhatdan o'tish</a>
        </div>
        <div class="card">
            <div class="badge new"> 🆕 Yangi</div>
            <div class="title"> SMM Kursi</div>
            <div class="text">
                Instagram va Telegram uchun kontent va reklama yuritish.
            </div>
            <a href="#" class="btn">Ro'yhatdan o'tish</a>
        </div>
    </div>
</body>

</html>
