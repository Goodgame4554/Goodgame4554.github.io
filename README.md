<!DOCTYPE html>
<html lang="ru">

<head>

    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"
    >

    <title>MOG</title>

    <script src="https://telegram.org/js/telegram-web-app.js"></script>

    <style>

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html,
        body {
            width: 100%;
            min-height: 100%;
        }

        body {

            min-height: 100vh;

            background:
                radial-gradient(
                    circle at 50% 0%,
                    #303030 0%,
                    #141414 45%,
                    #050505 100%
                );

            color: #ffffff;

            font-family:
                Arial,
                Helvetica,
                sans-serif;

            display: flex;

            align-items: center;

            justify-content: center;

            padding: 25px;

            overflow: hidden;
        }

        .container {

            width: 100%;

            max-width: 430px;

            text-align: center;
        }

        .logo {

            font-size: 90px;

            margin-bottom: 10px;

            filter:
                drop-shadow(
                    0 10px 30px
                    rgba(255, 255, 255, 0.08)
                );

            animation: float 3s ease-in-out infinite;
        }

        .name {

            font-size: 42px;

            font-weight: 900;

            letter-spacing: 6px;

            margin-bottom: 10px;
        }

        .tagline {

            color: #858585;

            font-size: 15px;

            margin-bottom: 30px;
        }

        .card {

            padding: 30px 24px;

            border-radius: 26px;

            background:
                rgba(255, 255, 255, 0.06);

            border:
                1px solid
                rgba(255, 255, 255, 0.09);

            box-shadow:
                0 20px 70px
                rgba(0, 0, 0, 0.45);

            backdrop-filter: blur(15px);
        }

        .badge {

            display: inline-block;

            padding: 8px 14px;

            border-radius: 100px;

            background:
                rgba(255, 190, 40, 0.12);

            color: #ffbf35;

            font-size: 12px;

            font-weight: 800;

            letter-spacing: 1px;

            margin-bottom: 20px;
        }

        .title {

            font-size: 25px;

            font-weight: 900;

            margin-bottom: 12px;
        }

        .text {

            color: #999999;

            font-size: 15px;

            line-height: 1.6;
        }

        .loader {

            width: 42px;

            height: 42px;

            margin: 26px auto 0;

            border:
                3px solid
                rgba(255, 255, 255, 0.1);

            border-top-color: #ffffff;

            border-radius: 50%;

            animation:
                spin 1s linear infinite;
        }

        .footer {

            margin-top: 25px;

            color: #454545;

            font-size: 11px;

            letter-spacing: 1px;
        }

        @keyframes spin {

            to {
                transform: rotate(360deg);
            }

        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-8px);
            }

        }

    </style>

</head>


<body>

    <div class="container">

        <div class="logo">
            🗿
        </div>

        <div class="name">
            MOG
        </div>

        <div class="tagline">
            LEVEL UP YOUR MOG
        </div>


        <div class="card">

            <div class="badge">
                🚧 В РАЗРАБОТКЕ
            </div>

            <div class="title">
                Мы в разработке
            </div>

            <div class="text">
                MOG Web App ещё создаётся.
                <br><br>
                Скоро здесь появятся
                прокачка, SUB-уровни,
                профиль, рейтинги
                и другие возможности.
            </div>

            <div class="loader"></div>

        </div>


        <div class="footer">
            MOG • 2026
        </div>

    </div>


    <script>

        const tg = window.Telegram.WebApp;

        tg.ready();

        tg.expand();

    </script>

</body>

</html>
