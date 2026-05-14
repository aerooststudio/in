<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صفحه من | GitHub Pages</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tahoma', 'Segoe UI', system-ui, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 30px;
            padding: 40px 30px;
            max-width: 700px;
            width: 100%;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
            text-align: center;
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .avatar {
            width: 120px;
            height: 120px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        h1 {
            color: #333;
            font-size: 2.2rem;
            margin-bottom: 10px;
        }

        .badge {
            background: #667eea;
            color: white;
            padding: 8px 20px;
            border-radius: 50px;
            display: inline-block;
            font-size: 0.9rem;
            margin-bottom: 20px;
        }

        .bio {
            color: #555;
            line-height: 1.8;
            margin: 20px 0;
            font-size: 1.1rem;
        }

        .links {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
            margin: 30px 0;
        }

        .btn {
            background: #f0f0f0;
            color: #333;
            padding: 12px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn:hover {
            background: #667eea;
            color: white;
            transform: scale(1.05);
        }

        .footer {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 2px solid #eee;
            color: #888;
            font-size: 0.8rem;
        }

        @media (max-width: 500px) {
            .card {
                padding: 25px;
            }
            h1 {
                font-size: 1.6rem;
            }
            .btn {
                padding: 8px 18px;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <div class="card">
        <div class="avatar">
            🚀
        </div>
        
        <h1>سلام! من [نام شما] هستم</h1>
        <div class="badge">
            🌟 توسعه‌دهنده وب | علاقه‌مند به تکنولوژی
        </div>
        
        <div class="bio">
            به صفحه شخصی من خوش آمدید! <br>
            من عاشق کدنویسی، یادگیری چیزهای جدید و ساخت پروژه‌های خلاقانه هستم.
            این صفحه با ❤️ روی GitHub Pages ساخته شده است.
        </div>
        
        <div class="links">
            <a href="https://github.com/[USERNAME]" class="btn" target="_blank">
                📂 گیت‌هاب من
            </a>
            <a href="https://twitter.com/[USERNAME]" class="btn" target="_blank">
                🐦 توییتر
            </a>
            <a href="mailto:your@email.com" class="btn">
                📧 ایمیل بزن
            </a>
            <a href="#" class="btn">
                📝 وبلاگ
            </a>
        </div>
        
        <div class="footer">
            ✨ ساخته شده با HTML و CSS ساده | 🎉 ۲۰۲۶
        </div>
    </div>
</body>
</html>
