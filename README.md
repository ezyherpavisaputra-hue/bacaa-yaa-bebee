# bacaa-yaa-bebee
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bersyukur Banget Punya Kamu Sayang</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #ffe5ec, #ffc2d1);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            padding: 20px;
        }

        .container {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(223, 73, 133, 0.2);
            max-width: 500px;
            width: 100%;
            text-align: center;
            border: 2px solid #fff;
            animation: fadeIn 1.5s ease-in-out;
            position: relative;
        }

        h1 {
            color: #ff477e;
            font-size: 1.8rem;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .heart-icon {
            font-size: 3rem;
            color: #ff477e;
            margin-bottom: 15px;
            animation: heartbeat 1.2s infinite;
        }

        .message {
            color: #4a4a4a;
            line-height: 1.6;
            font-size: 1.05rem;
            text-align: justify;
            margin-bottom: 25px;
            white-space: pre-line;
        }

        .footer {
            font-style: italic;
            color: #ff7096;
            font-weight: 600;
        }

        /* Tombol Interaktif */
        .btn {
            background-color: #ff477e;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 1rem;
            border-radius: 25px;
            cursor: pointer;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 5px 15px rgba(255, 71, 126, 0.4);
        }

        .btn:hover {
            background-color: #ff5c8a;
            transform: scale(1.05);
        }

        /* Animasi */
        @keyframes heartbeat {
            0% { transform: scale(1); }
            20% { transform: scale(1.1); }
            40% { transform: scale(1.05); }
            60% { transform: scale(1.15); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Efek Hati Berjatuhan */
        .falling-heart {
            position: absolute;
            color: #ff7096;
            font-size: 1.5rem;
            animation: fall linear forwards;
            opacity: 0.7;
            pointer-events: none;
        }

        @keyframes fall {
            to {
                transform: translateY(105vh) rotate(360deg);
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="heart-icon">❤️</div>
        <h1>Bersyukur Banget Punya Kamu Sayang</h1>
        
        <div class="message">
            Hai sayang,

            Lewat tulisan singkat ini, aku cuma mau bilang kalau kehadiran kamu di hidupku itu adalah salah satu hal terbaik yang pernah terjadi. Setiap hari, aku selalu merasa beruntung karena punya kamu yang sabar, penyayang, dan selalu ada buat aku.

            Terima kasih ya sudah bertahan sampai sekarang, sudah menerima segala kekuranganku, dan selalu jadi alasan aku buat tersenyum. Aku bersyukur banget bisa memiliki kamu, berbagi cerita, dan berjuang bareng kamu.

            Tetap sama-sama terus ya, sayang? Aku sayang banget sama kamu.
        </div>

        <button class="btn" onclick="createHearts()">Klik Ini Dong!</button>
        <div class="footer" style="margin-top: 20px;">— Dari yang selalu sayang kamu</div>
    </div>

    <script>
        // Fungsi untuk membuat efek hati bertaburan saat tombol diklik
        function createHearts() {
            for (let i = 0; i < 20; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.classList.add('falling-heart');
                    heart.innerHTML = '❤️';
                    
                    // Posisi acak di layar
                    heart.style.left = Math.random() * 100 + 'vw';
                    heart.style.top = '-5vh';
                    
                    // Kecepatan dan ukuran acak
                    const duration = Math.random() * 2 + 2; // antara 2s sampai 4s
                    heart.style.animationDuration = duration + 's';
                    heart.style.fontSize = Math.random() * 1.5 + 1 + 'rem';
                    
                    document.body.appendChild(heart);
                    
                    // Hapus elemen setelah animasi selesai
                    setTimeout(() => {
                        heart.remove();
                    }, duration * 1000);
                }, i * 100);
            }
        }
    </script>

</body>
</html>
