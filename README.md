<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nguyễn Thị Ngọc Anh • Trang cá nhân</title>
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      background: linear-gradient(135deg, #ffd6e8, #ffb3d2);
      color: #fff;
      overflow-x: hidden;
    }
    header {
      text-align: center;
      padding: 100px 20px;
      position: relative;
      font-family: 'Great Vibes', cursive;
    }
    header h1 {
      font-size: 60px;
      margin-bottom: 15px;
      font-weight: 600;
      text-shadow: 0 0 25px rgba(255,255,255,0.9);
    }
    header p {
      font-size: 22px;
      opacity: .9;
      text-shadow: 0 0 15px rgba(255,255,255,0.8);
    }
    .container {
      max-width: 1000px;
      margin: auto;
      background: rgba(255,255,255,0.05);
      padding: 50px;
      border-radius: 25px;
      backdrop-filter: blur(15px);
      box-shadow: 0 0 80px rgba(255,0,128,0.5);
      position: relative;
    }
    .section-title {
      font-size: 36px;
      margin-bottom: 20px;
      font-weight: 600;
      border-left: 8px solid #ff80b3;
      padding-left: 15px;
    }
    .info {
      font-size: 21px;
      line-height: 1.8;
      margin-bottom: 25px;
    }
    .hobby-list {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      padding: 0;
      list-style: none;
      margin: 25px 0;
    }
    .hobby-list li {
      background: rgba(255,255,255,0.15);
      padding: 16px 30px;
      border-radius: 35px;
      font-size: 21px;
      backdrop-filter: blur(8px);
    }
    .profile-pic {
      width: 200px;
      height: 200px;
      border-radius: 50%;
      object-fit: cover;
      border: 5px solid #fff;
      box-shadow: 0 0 30px rgba(255,255,255,0.6);
      margin: 20px auto;
      display: block;
    }
    footer {
      text-align: center;
      padding: 50px 20px;
      opacity: .8;
      font-size: 18px;
    }
    .heart {
      position: absolute;
      width: 15px;
      height: 15px;
      background: pink;
      transform: rotate(-45deg);
      animation: heartAnim linear infinite;
    }
    .heart::before, .heart::after {
      content: '';
      position: absolute;
      width: 15px;
      height: 15px;
      background: pink;
      border-radius: 50%;
    }
    .heart::before { top: -7.5px; left: 0; }
    .heart::after { left: 7.5px; top: 0; }
    @keyframes heartAnim {
      0% {transform: translateY(0) rotate(-45deg) scale(0.5); opacity:0.6;}
      50% {opacity: 1;}
      100% {transform: translateY(-700px) rotate(-45deg) scale(1); opacity:0;}
    }
  </style>
</head>
<body>
  <header>
    <h1>Nguyễn Thị Ngọc Anh</h1>
    <p>Học sinh lớp 12C9 • THPT Hoàng Quốc Việt</p>
    <img src="profile.jpg" alt="Ngọc Anh" class="profile-pic">
    <div id="hearts"></div>
  </header>

  <div class="container">
    <h2 class="section-title">Giới thiệu</h2>
    <p class="info">
      Xin chào! Mình là <strong>Nguyễn Thị Ngọc Anh</strong>, sinh ngày <strong>08/04/2008</strong>. Hiện mình là học sinh lớp 12C9 tại THPT Hoàng Quốc Việt.
      Mình là một cô gái năng động, yêu thích sáng tạo và luôn muốn thử thách bản thân với những trải nghiệm mới mẻ trong học tập và cuộc sống.
    </p>

    <h2 class="section-title">Sở thích</h2>
    <ul class="hobby-list">
      <li>🎨 Vẽ tranh và minh họa</li>
      <li>🎬 Xem phim điện ảnh và hoạt hình</li>
      <li>📝 Học tiếng Anh và khám phá ngôn ngữ</li>
      <li>📚 Đọc sách và truyện sáng tạo</li>
      <li>🎵 Nghe nhạc để thư giãn</li>
    </ul>

    <h2 class="section-title">Định hướng & Thông điệp</h2>
    <p class="info">
      Mình mong muốn phát triển khả năng sáng tạo và tư duy thẩm mỹ qua hội họa, đồng thời trau dồi kỹ năng học tập để mở rộng cơ hội tương lai.
      Luôn nỗ lực, kiên nhẫn và trân trọng mọi trải nghiệm trong cuộc sống.
      Tin rằng sự chăm chỉ và đam mê sẽ giúp mình vươn tới những điều tuyệt vời.
    </p>
  </div>

  <footer>
    © 2025 • Trang cá nhân của Nguyễn Thị Ngọc Anh
  </footer>

  <script>
    const heartsContainer = document.getElementById('hearts');
    for(let i=0; i<40; i++){
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.animationDuration = (Math.random()*5+3) + 's';
      heart.style.width = heart.style.height = (Math.random()*12+8) + 'px';
      heartsContainer.appendChild(heart);
    }
  </script>
</body>
</html>
