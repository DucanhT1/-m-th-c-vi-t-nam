mkdir am-thuc-viet-nam && cd am-thuc-viet-nam
# chép file vào đây và đổi tên thành index.html
git init
git add index.html
git commit -m "Trang giới thiệu ẩm thực Việt Nam"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/am-thuc-viet-nam.git
git push -u origin main
[index.html.html](https://github.com/user-attachments/files/35939085/index.html.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ẩm thực Việt Nam</title>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;700&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#fbf6ec;--surface:#fff;--text:#2a1f17;--muted:#6b5a4c;--accent:#c8321f;--accent2:#e8a317;--green:#3f7d3a;--border:#eadfcb;--hero1:#c8321f;--hero2:#e8a317;color-scheme:light;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17110d;--surface:#241a14;--text:#f3e9dc;--muted:#bba995;--accent:#ff6a4d;--accent2:#f3b93c;--green:#7bc275;--border:#3a2c22;--hero1:#8e1f12;--hero2:#b8800d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#17110d;--surface:#241a14;--text:#f3e9dc;--muted:#bba995;--accent:#ff6a4d;--accent2:#f3b93c;--green:#7bc275;--border:#3a2c22;--hero1:#8e1f12;--hero2:#b8800d;color-scheme:dark}
html{scroll-behavior:smooth;scroll-padding-top:70px}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:'Be Vietnam Pro',system-ui,sans-serif;line-height:1.65}
h1,h2,h3{font-family:'Playfair Display',Georgia,serif;line-height:1.2;margin:0}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--bg);border-bottom:1px solid var(--border);display:flex;gap:6px;align-items:center;justify-content:center;flex-wrap:wrap;padding:10px 16px}
nav a{color:var(--text);text-decoration:none;font-size:14px;font-weight:500;padding:6px 12px;border-radius:99px}
nav a:hover{background:var(--surface);color:var(--accent)}
.hero{background:linear-gradient(135deg,var(--hero1),var(--hero2));color:#fff;text-align:center;padding:90px 20px 80px}
.hero .big{font-size:64px}
.hero h1{font-size:clamp(36px,7vw,68px);margin:10px 0 14px}
.hero p{max-width:620px;margin:0 auto 26px;font-size:18px;opacity:.95}
.btn{display:inline-block;background:#fff;color:#c8321f;font-weight:700;text-decoration:none;padding:12px 26px;border-radius:99px}
section{max-width:1040px;margin:0 auto;padding:64px 20px}
.tag{color:var(--accent);font-weight:700;font-size:13px;letter-spacing:.12em;text-transform:uppercase}
h2{font-size:clamp(28px,4.5vw,40px);margin:6px 0 14px}
.lead{color:var(--muted);max-width:680px;margin:0 0 30px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}
.card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:22px}
.card .e{font-size:34px}
.card h3{font-size:19px;margin:8px 0 6px}
.card p{margin:0;color:var(--muted);font-size:15px}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:22px}
.tabs button{font:inherit;font-weight:500;cursor:pointer;background:var(--surface);color:var(--text);border:1px solid var(--border);padding:10px 20px;border-radius:99px}
.tabs button.on{background:var(--accent);color:#fff;border-color:var(--accent)}
.panel{display:none}.panel.on{display:block}
.panel .intro{background:var(--surface);border-left:4px solid var(--accent2);padding:16px 20px;border-radius:0 12px 12px 0;margin-bottom:18px;color:var(--muted)}
.five{display:flex;flex-wrap:wrap;gap:12px}
.five div{flex:1 1 140px;text-align:center;padding:20px 10px;border-radius:16px;color:#fff;font-weight:700}
.five small{display:block;font-weight:400;opacity:.9;margin-top:4px}
.tips li{margin-bottom:10px}
footer{text-align:center;padding:40px 20px;color:var(--muted);border-top:1px solid var(--border);font-size:14px}
.card.click{cursor:pointer;transition:transform .15s,border-color .15s}
.card.click:hover{transform:translateY(-3px);border-color:var(--accent)}
.card.click::after{content:"Xem cách nấu & địa chỉ →";display:block;margin-top:12px;font-size:13px;font-weight:700;color:var(--accent)}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:50;display:none;align-items:center;justify-content:center;padding:16px}
.ov.on{display:flex}
.modal{background:var(--surface);color:var(--text);border-radius:20px;max-width:620px;width:100%;max-height:88vh;overflow-y:auto;padding:28px;position:relative}
.modal h3{font-size:28px;margin-bottom:4px}
.modal h4{margin:20px 0 8px;color:var(--accent);font-size:15px;text-transform:uppercase;letter-spacing:.06em}
.modal ol,.modal ul{margin:0;padding-left:20px}
.modal li{margin-bottom:6px}
.modal .x{position:absolute;top:12px;right:14px;font-size:26px;background:none;border:0;color:var(--muted);cursor:pointer;line-height:1}
.modal .note{font-size:13px;color:var(--muted);margin-top:14px}
.maps{display:inline-block;margin-top:10px;background:var(--accent);color:#fff;text-decoration:none;font-weight:700;padding:10px 18px;border-radius:99px;font-size:14px}
.city{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:20px}
.city h3{font-size:21px;margin-bottom:10px}
.city ul{list-style:none;margin:0;padding:0}
.city li{padding:10px 0;border-top:1px solid var(--border);font-size:14.5px;color:var(--muted)}
.city li b{color:var(--text);display:block}
.city li a{color:var(--accent);font-weight:700;text-decoration:none;margin-left:6px;white-space:nowrap}
.e{height:120px;border-radius:12px;background:linear-gradient(135deg,var(--bg),var(--border));display:flex;align-items:center;justify-content:center;margin-bottom:6px}
.e svg{width:100%;height:100%}
</style>
</head>
<body>
<nav>
  <a href="#vung">Ba miền</a><a href="#mon">Món nổi bật</a><a href="#hoa">Hài hòa</a><a href="#diachi">Địa chỉ</a><a href="#meo">Thưởng thức</a>
</nav>

<header class="hero">
  <div class="big">🍜</div>
  <h1>Ẩm thực Việt Nam</h1>
  <p>Tinh tế, cân bằng và đậm đà bản sắc – hành trình vị giác từ sáng sớm vỉa hè Hà Nội đến chợ nổi miền Tây.</p>
  <a class="btn" href="#vung">Khám phá ngay</a>
</header>

<section id="vung">
  <div class="tag">Ba miền, ba phong vị</div>
  <h2>Mỗi vùng đất một hương vị</h2>
  <p class="lead">Khí hậu, thổ nhưỡng và lịch sử khác nhau đã tạo nên ba trường phái ẩm thực riêng biệt.</p>
  <div class="tabs" role="tablist">
    <button class="on" data-t="bac">Miền Bắc</button>
    <button data-t="trung">Miền Trung</button>
    <button data-t="nam">Miền Nam</button>
  </div>
  <div class="panel on" id="bac">
    <div class="intro">Thanh tao, nhẹ nhàng, ít cay, ít ngọt. Chú trọng vị nguyên bản của nguyên liệu và nước dùng trong, ngọt thanh.</div>
    <div class="grid">
      <div class="card"><div class="e">🍲</div><h3>Phở Hà Nội</h3><p>Nước dùng ninh xương bò nhiều giờ, thơm quế, hồi, gừng nướng.</p></div>
      <div class="card"><div class="e">🍥</div><h3>Bún chả</h3><p>Chả nướng than hoa thơm lừng, ăn cùng bún, rau sống và nước chấm chua ngọt.</p></div>
      <div class="card"><div class="e">🍚</div><h3>Cốm làng Vòng</h3><p>Hạt cốm xanh dẻo thơm, món quà đặc trưng của mùa thu Hà Nội.</p></div>
      <div class="card"><div class="e">🦀</div><h3>Bún riêu cua</h3><p>Nước dùng chua nhẹ từ cà chua, riêu cua béo bùi, đậu rán và rau sống.</p></div>
      <div class="card"><div class="e">🥞</div><h3>Bánh cuốn Thanh Trì</h3><p>Lớp bánh mỏng tang hấp nóng, nhân thịt mộc nhĩ, chấm nước mắm pha.</p></div>
      <div class="card"><div class="e">🐔</div><h3>Gà luộc, xôi gấc</h3><p>Món mâm cỗ ngày Tết: gà luộc vàng da và xôi gấc đỏ may mắn.</p></div>
      <div class="card"><div class="e">🍵</div><h3>Chè sen, trà sen Tây Hồ</h3><p>Hương sen thanh tao, thể hiện nét tinh tế của người Tràng An.</p></div>
    </div>
  </div>
  <div class="panel" id="trung">
    <div class="intro">Đậm đà, cay nồng, màu sắc rực rỡ. Ảnh hưởng của ẩm thực cung đình Huế với cách trình bày cầu kỳ.</div>
    <div class="grid">
      <div class="card"><div class="e">🌶️</div><h3>Bún bò Huế</h3><p>Nước dùng sả, ruốc, ớt cay nồng; sợi bún to, giò heo và chả cua.</p></div>
      <div class="card"><div class="e">🥘</div><h3>Mì Quảng</h3><p>Sợi mì vàng, nước lèo ít mà đậm, ăn kèm bánh tráng nướng giòn.</p></div>
      <div class="card"><div class="e">🥟</div><h3>Cao lầu Hội An</h3><p>Sợi mì dai đặc biệt, thịt xá xíu, rau sống – chỉ ngon nhất ở phố cổ.</p></div>
      <div class="card"><div class="e">🍤</div><h3>Bánh bèo, nậm, lọc</h3><p>Bộ ba bánh Huế nhỏ xinh, nhân tôm chấy, thịt, chấm nước mắm ngọt cay.</p></div>
      <div class="card"><div class="e">🍢</div><h3>Nem lụi</h3><p>Thịt heo xiên sả nướng than, cuốn bánh tráng với rau và chấm tương đặc.</p></div>
      <div class="card"><div class="e">🍗</div><h3>Cơm gà Tam Kỳ</h3><p>Cơm nấu bằng nước luộc gà vàng óng, gà xé phay trộn hành tây.</p></div>
      <div class="card"><div class="e">🥠</div><h3>Bánh bột lọc</h3><p>Vỏ trong suốt dai dai, nhân tôm thịt, gói lá chuối thơm.</p></div>
    </div>
  </div>
  <div class="panel" id="nam">
    <div class="intro">Phóng khoáng, ngọt đậm, nhiều rau và trái cây nhiệt đới. Gần gũi sông nước với đủ loại cá, tôm, nước cốt dừa.</div>
    <div class="grid">
      <div class="card"><div class="e">🥖</div><h3>Hủ tiếu Nam Vang</h3><p>Nước dùng ngọt từ xương và tôm khô, sợi hủ tiếu dai mềm.</p></div>
      <div class="card"><div class="e">🍛</div><h3>Cơm tấm Sài Gòn</h3><p>Cơm tấm với sườn nướng, bì, chả trứng và nước mắm pha chuẩn vị.</p></div>
      <div class="card"><div class="e">🥥</div><h3>Bánh xèo miền Tây</h3><p>Vỏ bánh vàng giòn nhân tôm thịt, cuốn rau rừng chấm mắm.</p></div>
      <div class="card"><div class="e">🍜</div><h3>Bún mắm</h3><p>Nước dùng mắm cá linh đậm đà, tôm, mực, thịt quay và rau đồng.</p></div>
      <div class="card"><div class="e">🐟</div><h3>Cá lóc nướng trui</h3><p>Cá nướng nguyên con trên rơm, cuốn bánh tráng với rau sống, chấm mắm me.</p></div>
      <div class="card"><div class="e">🍲</div><h3>Canh chua cá</h3><p>Chua của me, ngọt của cá, thơm bạc hà, thơm và rau om.</p></div>
      <div class="card"><div class="e">🍧</div><h3>Chè ba màu, sâm bổ lượng</h3><p>Thức giải nhiệt đặc trưng của Sài Gòn nóng bức.</p></div>
    </div>
  </div>
</section>

<section id="mon">
  <div class="tag">Không thể bỏ lỡ</div>
  <h2>Những món nổi bật</h2>
  <p class="lead">Những cái tên đã chinh phục thực khách khắp thế giới.</p>
  <div class="grid">
    <div class="card"><div class="e">🥖</div><h3>Bánh mì</h3><p>Ổ bánh giòn rụm nhồi pate, thịt, đồ chua, rau thơm – từng được nhiều bảng xếp hạng ẩm thực quốc tế vinh danh.</p></div>
    <div class="card"><div class="e">🌯</div><h3>Gỏi cuốn</h3><p>Bánh tráng cuốn tôm, thịt, bún, rau tươi, chấm tương đậu phộng. Thanh mát, ít dầu mỡ.</p></div>
    <div class="card"><div class="e">☕</div><h3>Cà phê trứng</h3><p>Sáng tạo của Hà Nội: lớp kem trứng đánh bông béo ngậy trên nền cà phê đậm.</p></div>
    <div class="card"><div class="e">🍮</div><h3>Chè</h3><p>Hàng chục loại chè từ đậu, nước cốt dừa, trái cây – món tráng miệng ngọt mát.</p></div>
    <div class="card"><div class="e">🥢</div><h3>Nem rán</h3><p>Chả giò vàng giòn nhân thịt, miến, mộc nhĩ, ăn cùng rau sống và nước mắm.</p></div>
    <div class="card"><div class="e">🐟</div><h3>Chả cá Lã Vọng</h3><p>Cá lăng nướng nghệ, rán trên chảo nóng cùng thì là và hành, ăn với bún và mắm tôm.</p></div>
    <div class="card"><div class="e">🍚</div><h3>Xôi các loại</h3><p>Xôi xéo, xôi gấc, xôi lạc, xôi ngũ sắc – bữa sáng dẻo thơm, no lâu.</p></div>
    <div class="card"><div class="e">🥗</div><h3>Gỏi đu đủ, gỏi ngó sen</h3><p>Vị chua cay mặn ngọt hòa quyện, giòn sần sật, thêm tôm thịt và rau thơm.</p></div>
    <div class="card"><div class="e">🥩</div><h3>Bò lá lốt</h3><p>Thịt bò cuộn lá lốt nướng thơm, ăn với bún, rau sống và mắm nêm.</p></div>
    <div class="card"><div class="e">🍌</div><h3>Chuối chiên, bánh chuối nướng</h3><p>Món ăn vặt dân dã: vàng giòn bên ngoài, ngọt mềm bên trong.</p></div>
    <div class="card"><div class="e">🥤</div><h3>Sinh tố, nước mía</h3><p>Giải khát nhiệt đới từ bơ, mãng cầu, xoài, nước mía lau ép tươi.</p></div>
    <div class="card"><div class="e">🍢</div><h3>Ăn vặt vỉa hè</h3><p>Bánh tráng trộn, xiên nướng, nem chua rán, trứng vịt lộn – thiên đường ăn vặt.</p></div>
  </div>
</section>

<section id="hoa">
  <div class="tag">Triết lý ẩm thực</div>
  <h2>Hài hòa ngũ vị, ngũ sắc</h2>
  <p class="lead">Người Việt đề cao sự cân bằng âm – dương, nóng – lạnh trong từng bữa ăn: mỗi món là sự phối hợp của năm vị và năm màu.</p>
  <div class="five">
    <div style="background:#c8321f">Cay<small>ớt, tiêu, gừng</small></div>
    <div style="background:#b8860b">Ngọt<small>đường, nước dừa</small></div>
    <div style="background:#3f7d3a">Chua<small>chanh, me, giấm</small></div>
    <div style="background:#6d4c41">Mặn<small>nước mắm, muối</small></div>
    <div style="background:#5d6d3c">Đắng<small>khổ qua, rau đắng</small></div>
  </div>
  <p class="lead" style="margin-top:24px">Nước mắm – “linh hồn” của bếp Việt – cùng vô số loại rau thơm như húng quế, ngò gai, tía tô, kinh giới giúp món ăn vừa đậm đà vừa tươi mát.</p>
</section>

<section id="diachi">
  <div class="tag">Từ Bắc tới Nam</div>
  <h2>Địa chỉ ăn ngon khắp Việt Nam</h2>
  <p class="lead">Gợi ý những quán nổi tiếng từng địa phương. Bấm “Bản đồ” để mở Google Maps.</p>
  <div class="grid" style="grid-template-columns:repeat(auto-fit,minmax(290px,1fr))">
    <div class="city"><h3>🏛️ Hà Nội</h3><ul>
      <li><b>Phở Thìn</b>Phở bò · 13 Lò Đúc, Hai Bà Trưng</li>
      <li><b>Bún chả Hương Liên</b>Bún chả · 24 Lê Văn Hưu, Hai Bà Trưng</li>
      <li><b>Chả cá Thăng Long</b>Chả cá · 21 Đường Thành, Hoàn Kiếm</li>
      <li><b>Bánh cuốn Bà Hoành</b>Bánh cuốn · 66 Tô Hiến Thành, Hai Bà Trưng</li>
      <li><b>Xôi Yến</b>Xôi · 35B Nguyễn Hữu Huân, Hoàn Kiếm</li>
      <li><b>Cà phê Giảng</b>Cà phê trứng · 39 Nguyễn Hữu Huân, Hoàn Kiếm</li>
    </ul></div>
    <div class="city"><h3>🏰 Huế</h3><ul>
      <li><b>Bún bò Bà Tuyết</b>Bún bò Huế · 47 Nguyễn Công Trứ</li>
      <li><b>Bún bò Mệ Kéo</b>Bún bò Huế · 20 Lê Quý Đôn</li>
      <li><b>Quán Hạnh</b>Bánh bèo, nậm, lọc, bánh khoái · 11 Phạm Hồng Thái</li>
    </ul></div>
    <div class="city"><h3>🌉 Đà Nẵng</h3><ul>
      <li><b>Mì Quảng Bà Mua</b>Mì Quảng · 19 Trần Bình Trọng</li>
      <li><b>Mì Quảng 1A</b>Mì Quảng · 1A Hải Phòng, Hải Châu</li>
      <li><b>Bánh xèo Bà Dưỡng</b>Bánh xèo, nem lụi · K280/23 Hoàng Diệu</li>
    </ul></div>
    <div class="city"><h3>🏮 Hội An</h3><ul>
      <li><b>Cơm gà Bà Buội</b>Cơm gà · 22 Phan Chu Trinh</li>
      <li><b>Bánh mì Phượng</b>Bánh mì · 2B Phan Châu Trinh</li>
      <li><b>Cao lầu Thanh</b>Cao lầu · 26 Thái Phiên</li>
      <li><b>White Rose</b>Bánh bao bánh vạc · 533 Hai Bà Trưng</li>
    </ul></div>
    <div class="city"><h3>🌊 Nha Trang & Đà Lạt</h3><ul>
      <li><b>Nem nướng Đặng Văn Quyên</b>Nem nướng Ninh Hòa, Nha Trang · 16A Lãn Ông</li>
      <li><b>Bánh căn Nhà Chung</b>Bánh căn, Đà Lạt · 1 Nhà Chung</li>
    </ul></div>
    <div class="city"><h3>🌆 TP. Hồ Chí Minh</h3><ul>
      <li><b>Phở Hòa Pasteur</b>Phở · 260C Pasteur, Quận 3</li>
      <li><b>Bánh mì Huỳnh Hoa</b>Bánh mì · 26 Lê Thị Riêng, Quận 1</li>
      <li><b>Cơm tấm Ba Ghiền</b>Cơm tấm · 84 Đặng Văn Ngữ, Phú Nhuận</li>
      <li><b>Bánh xèo 46A</b>Bánh xèo · 46A Đinh Công Tráng, Quận 1</li>
    </ul></div>
    <div class="city"><h3>🌴 Vũng Tàu & miền Tây</h3><ul>
      <li><b>Bánh khọt Gốc Vú Sữa</b>Bánh khọt, Vũng Tàu · 14 Nguyễn Trường Tộ</li>
      <li><b>Chợ nổi Cái Răng</b>Hủ tiếu, bún trên ghè · Quận Cái Răng, Cần Thơ</li>
    </ul></div>
  </div>
  <p class="note" style="font-size:13px;color:var(--muted);margin-top:16px">Địa chỉ và giờ mở cửa có thể thay đổi, hãy kiểm tra lại trên bản đồ trước khi đến.</p>
</section>

<section id="meo">
  <div class="tag">Mẹo nhỏ</div>
  <h2>Thưởng thức như người bản địa</h2>
  <ul class="tips">
    <li>🌅 <b>Ăn sáng ngoài đường:</b> phở, xôi, bánh cuốn, bún riêu – ngon nhất khi ngồi ghế nhựa thấp bên vỉa hè.</li>
    <li>🌿 <b>Đừng quên rau sống:</b> rau thơm không phải món trang trí, hãy cho thật nhiều vào bát.</li>
    <li>🥣 <b>Tự nêm nếm:</b> chanh, ớt, tỏi ngâm giấm, tương ớt đặt sẵn trên bàn để bạn chỉnh theo khẩu vị.</li>
    <li>🥢 <b>Dùng đũa và thìa:</b> ăn bún, phở bằng đũa tay phải, thìa tay trái để húp nước dùng.</li>
  </ul>
</section>

<footer>Made with ❤️ dành cho những người yêu ẩm thực Việt Nam</footer>

<script>
document.querySelectorAll('.tabs button').forEach(function(b){
  b.addEventListener('click',function(){
    document.querySelectorAll('.tabs button').forEach(function(x){x.classList.remove('on')});
    document.querySelectorAll('.panel').forEach(function(p){p.classList.remove('on')});
    b.classList.add('on');
    document.getElementById(b.dataset.t).classList.add('on');
  });
});
</script>
<div class="ov" id="ov"><div class="modal" role="dialog" aria-modal="true"><button class="x" id="cl" aria-label="Đóng">×</button><div id="mb"></div></div></div>
<script>
var D={
"Phở Hà Nội":{i:"Xương bò, thịt bò (tái/chín), bánh phở, gừng, hành tây nướng, quế, hồi, thảo quả, hành lá, rau thơm",s:["Chần xương bò, rửa sạch rồi ninh 6–8 tiếng với gừng, hành nướng, quế, hồi, thảo quả.","Nêm muối, nước mắm, chút đường phèn; vớt bọt thường xuyên cho nước trong.","Chần bánh phở, xếp thịt bò thái mỏng lên trên, thêm hành lá.","Chan nước dùng thật nóng; ăn kèm chanh, ớt, giấm tỏi."],p:[["Phở Thìn","13 Lò Đúc, Hai Bà Trưng, Hà Nội"],["Phở Bát Đàn","49 Bát Đàn, Hoàn Kiếm, Hà Nội"]],q:"phở bò Hà Nội"},
"Bún chả":{i:"Thịt ba chỉ, thịt nạc vai băm, bún, đu đủ xanh, cà rốt, nước mắm, đường, giấm, tỏi, ớt, rau sống",s:["Ướp thịt với hành tím, tỏi, nước mắm, đường, mật ong, tiêu trong 1–2 tiếng.","Nướng thịt miếng và chả viên trên than hoa đến khi vàng thơm.","Pha nước chấm: nước mắm, đường, giấm, nước ấm theo tỉ lệ vừa ngọt chua; thả đu đủ, cà rốt ngâm.","Thả chả nướng vào bát nước chấm, ăn cùng bún và rau sống."],p:[["Bún chả Hương Liên","24 Lê Văn Hưu, Hai Bà Trưng, Hà Nội"],["Bún chả Đắc Kim","1 Hàng Mành, Hoàn Kiếm, Hà Nội"]],q:"bún chả Hà Nội"},
"Bún bò Huế":{i:"Xương heo, bắp bò, giò heo, sả, mắm ruốc, ớt, dầu điều, bún sợi to, chả cua, huyết, rau sống (bắp chuối, giá)",s:["Ninh xương, giò heo và bắp bò cùng sả đập dập khoảng 2 tiếng.","Hòa mắm ruốc với nước, lắng lấy phần trong, đổ vào nồi nước dùng.","Phi dầu điều với sả và ớt, cho vào nồi để lên màu đỏ cam, thơm cay.","Chần bún, xếp thịt, giò, chả, chan nước dùng; ăn với rau và chanh."],p:[["Bún bò Huế Bà Tuyết","47 Nguyễn Công Trứ, TP. Huế"]],q:"bún bò Huế"},
"Mì Quảng":{i:"Mì Quảng sợi vàng, thịt heo, tôm, nghệ, hành tím, đậu phộng rang, bánh tráng nướng, rau sống",s:["Ướp thịt và tôm với nghệ, hành tím, tỏi, nước mắm.","Xào sơ thịt tôm, thêm nước xương vừa đủ xăm xắp, đun nhỏ lửa cho đậm vị.","Trụng mì, cho vào tô cùng rau sống, chan ít nước lèo.","Rắc đậu phộng, hành, ăn kèm bánh tráng nướng bẻ nhỏ."],p:[["Mì Quảng 1A","1A Hải Phòng, Hải Châu, Đà Nẵng"]],q:"mì Quảng"},
"Cao lầu Hội An":{i:"Sợi cao lầu, thịt xá xíu, tóp mỡ, giá, rau thơm, nước dùng đậm đặc",s:["Nấu xá xíu: ướp thịt heo với ngũ vị hương, xì dầu, đường rồi om mềm.","Trụng sợi cao lầu qua nước sôi, để ráo.","Xếp mì, giá, rau sống, thịt thái lát, tóp mỡ chiên giòn.","Rưới một ít nước sốt xá xíu đậm đà, trộn đều khi ăn."],p:[["Cao lầu Thanh","26 Thái Phiên, Hội An, Quảng Nam"]],q:"cao lầu Hội An"},
"Cơm tấm Sài Gòn":{i:"Gạo tấm, sườn heo, bì, chả trứng, mỡ hành, dưa leo, cà chua, đồ chua, nước mắm pha",s:["Ướp sườn với sả, tỏi, đường, sữa đặc, nước mắm; nướng than đến cháy cạnh.","Nấu cơm tấm dẻo, phi hành lá với dầu thành mỡ hành.","Làm chả trứng: trứng, thịt băm, miến, mộc nhĩ rồi hấp chín.","Bày cơm, sườn, bì, chả, rưới mỡ hành, ăn với nước mắm ngọt cay."],p:[["Cơm tấm Ba Ghiền","84 Đặng Văn Ngữ, Phú Nhuận, TP.HCM"]],q:"cơm tấm Sài Gòn"},
"Bánh xèo miền Tây":{i:"Bột gạo, nghệ, nước cốt dừa, tôm, thịt ba chỉ, giá, hành lá, rau rừng, nước mắm chua ngọt",s:["Hòa bột gạo, bột nghệ, nước cốt dừa, nước lạnh và hành lá thành bột lỏng.","Phi thơm hành, xào tôm thịt cho vào chảo nóng.","Đổ bột, tráng mỏng, thêm giá, đậy nắp 1 phút rồi để lửa vừa cho giòn.","Gập đôi, cuốn rau rừng và bánh tráng, chấm nước mắm."],p:[["Bánh xèo Bà Dưỡng","K280/23 Hoàng Diệu, Đà Nẵng"]],q:"bánh xèo"},
"Bánh mì":{i:"Ổ bánh mì, pate, thịt nguội, chả lụa, bơ, đồ chua, dưa leo, rau mùi, ớt, nước sốt",s:["Nướng ổ bánh mì cho vỏ giòn rụm.","Phết bơ và pate, xếp thịt nguội, chả lụa.","Thêm đồ chua, dưa leo, rau mùi, ớt.","Rưới xì dầu hoặc nước sốt rồi thưởng thức khi còn nóng."],p:[["Bánh mì Phượng","2B Phan Châu Trinh, Hội An, Quảng Nam"],["Bánh mì Huỳnh Hoa","26 Lê Thị Riêng, Quận 1, TP.HCM"]],q:"bánh mì"},
"Gỏi cuốn":{i:"Bánh tráng, tôm luộc, thịt ba chỉ luộc, bún, xà lách, húng, hẹ, đậu phộng, tương hoisin",s:["Luộc tôm và thịt, thái lát mỏng.","Nhúng bánh tráng qua nước, trải ra, xếp rau, bún, thịt, tôm.","Cuộn chặt tay, nhét cọng hẹ ở đầu cho đẹp.","Chấm tương hoisin trộn tương đậu phộng, rắc đậu phộng."],p:[],q:"gỏi cuốn"},
"Cà phê trứng":{i:"Lòng đỏ trứng gà, sữa đặc, cà phê pha phin đậm, một ít bơ hoặc mật ong",s:["Pha cà phê phin thật đậm, giữ nóng.","Đánh lòng đỏ trứng với sữa đặc đến khi bông mịn, màu vàng nhạt.","Rót cà phê ra cốc, múc kem trứng phủ lên trên.","Thưởng thức khi còn ấm, khuấy nhẹ hoặc ăn từng lớp."],p:[["Cà phê Giảng","39 Nguyễn Hữu Huân, Hoàn Kiếm, Hà Nội"],["Cà phê Đinh","13 Đinh Tiên Hoàng, Hoàn Kiếm, Hà Nội"]],q:"cà phê trứng"},
"Nem rán":{i:"Thịt heo băm, miến, mộc nhĩ, nấm hương, cà rốt, trứng, hành, bánh đa nem, dầu ăn",s:["Trộn thịt với miến, mộc nhĩ, nấm hương, cà rốt thái nhỏ, trứng, hành, gia vị.","Cuộn nhân vào bánh đa nem, cuốn chặt.","Chiên ngập dầu lửa vừa đến vàng giòn.","Ăn nóng với bún, rau sống, nước mắm chua ngọt."],p:[],q:"nem rán"},
"Chả cá Lã Vọng":{i:"Cá lăng phi lê, nghệ, riềng, mẻ, thì là, hành lá, bún, lạc rang, mắm tôm",s:["Ướp cá với nghệ, riềng, mẻ, nước mắm khoảng 1–2 tiếng.","Nướng sơ cá trên than hoa.","Rán cá trên chảo nóng ngay tại bàn, thêm thì là và hành lá.","Ăn với bún, lạc rang, rau thơm và mắm tôm."],p:[["Chả cá Thăng Long","21 Đường Thành, Hoàn Kiếm, Hà Nội"],["Chả cá Lã Vọng","14 Chả Cá, Hoàn Kiếm, Hà Nội"]],q:"chả cá Lã Vọng"},
"Canh chua cá":{i:"Cá lóc, me, cà chua, dứa, đậu bắp, giá, bạc hà, rau om, ngò gai, tỏi, ớt",s:["Nấu nước me, lọc bỏ bã.","Cho cà chua, dứa vào nước me, nêm đường, nước mắm cho ngọt chua.","Thả cá, đậu bắp, bạc hà; nấu đến khi cá chín.","Tắt bếp, cho giá, rau om, ngò gai, tỏi phi thơm."],p:[],q:"canh chua cá"}
};
var ov=document.getElementById('ov'),mb=document.getElementById('mb');
function esc(t){var d=document.createElement('div');d.textContent=t;return d.innerHTML}
function openDish(card){
  var n=card.querySelector('h3').textContent,e=card.querySelector('.e').innerHTML,desc=card.querySelector('p').textContent,x=D[n],h='<div class="e" style="height:150px;font-size:56px">'+e+'</div><h3>'+esc(n)+'</h3><p style="color:var(--muted);margin:6px 0 0">'+esc(desc)+'</p>';
  if(x){
    h+='<h4>Nguyên liệu</h4><p style="margin:0">'+esc(x.i)+'</p><h4>Cách nấu</h4><ol>'+x.s.map(function(s){return '<li>'+esc(s)+'</li>'}).join('')+'</ol>';
  }else{h+='<h4>Cách nấu</h4><p style="margin:0;color:var(--muted)">Công thức chi tiết của món này đang được cập nhật.</p>';}
  h+='<h4>Địa chỉ quán nên thử</h4>';
  if(x&&x.p.length){h+='<ul>'+x.p.map(function(p){return '<li><b>'+esc(p[0])+'</b><br>'+esc(p[1])+'</li>'}).join('')+'</ul>';}
  else{h+='<p style="margin:0;color:var(--muted)">Hãy tìm quán gần bạn trên bản đồ.</p>';}
  var q=(x&&x.q?x.q:n)+' quán ngon';
  h+='<a class="maps" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query='+encodeURIComponent(q)+'">📍 Tìm quán gần bạn</a> <a class="maps" style="background:var(--green)" target="_blank" rel="noopener" href="https://www.google.com/search?tbm=isch&q='+encodeURIComponent(n+' món ăn Việt Nam')+'">🖼️ Xem hình ảnh</a><p class="note">Địa chỉ, giờ mở cửa có thể thay đổi, bạn nên kiểm tra lại trước khi đến.</p>';
  mb.innerHTML=h;ov.classList.add('on');document.body.style.overflow='hidden';ov.querySelector('.modal').scrollTop=0;
}
function closeD(){ov.classList.remove('on');document.body.style.overflow=''}
var P={
soup:function(a,b){return '<ellipse cx="100" cy="106" rx="64" ry="6" fill="#0002"/><path d="M32 58H168A68 46 0 0 1 32 58Z" fill="#f7f2e8" stroke="#0001" stroke-width="2"/><ellipse cx="100" cy="58" rx="68" ry="10" fill="'+a+'"/><path d="M58 57q10-7 20 0t20 0t20 0t20 0" stroke="#fff3cf" stroke-width="3" fill="none"/><circle cx="82" cy="54" r="7" fill="'+b+'"/><circle cx="114" cy="55" r="6" fill="'+b+'"/><circle cx="98" cy="52" r="4" fill="#6a994e"/><circle cx="128" cy="57" r="3" fill="#6a994e"/><path d="M82 40q-7-9 0-17M104 38q-7-9 0-17M126 40q-7-9 0-17" stroke="#fff9" stroke-width="3" fill="none" stroke-linecap="round"/><path d="M150 30L176 6M158 34L184 12" stroke="#c9a46b" stroke-width="3" stroke-linecap="round"/>'},
plate:function(a,b){return '<ellipse cx="100" cy="102" rx="74" ry="8" fill="#0002"/><ellipse cx="100" cy="84" rx="76" ry="22" fill="#fff" stroke="#0001" stroke-width="2"/><ellipse cx="100" cy="82" rx="58" ry="15" fill="#f1ece0"/><ellipse cx="86" cy="72" rx="34" ry="20" fill="'+a+'"/><ellipse cx="126" cy="79" rx="22" ry="12" fill="'+b+'"/><circle cx="76" cy="64" r="3" fill="#fff6"/><circle cx="94" cy="68" r="3" fill="#fff6"/><circle cx="84" cy="76" r="3" fill="#fff6"/><circle cx="150" cy="72" r="5" fill="#6a994e"/><circle cx="156" cy="79" r="4" fill="#d62828"/>'},
bread:function(a,b){return '<g transform="rotate(-14 100 60)"><rect x="26" y="42" width="148" height="42" rx="21" fill="#d9984a"/><path d="M56 46l12 34M86 46l12 34M116 46l12 34M146 46l8 34" stroke="#b8782f" stroke-width="3" stroke-linecap="round"/><path d="M40 50q60-10 120 0" stroke="#6a994e" stroke-width="6" fill="none" stroke-linecap="round"/><path d="M44 56q56-8 112 0" stroke="'+a+'" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M48 60q52-6 104 0" stroke="'+b+'" stroke-width="4" fill="none" stroke-linecap="round"/></g>'},
roll:function(a,b){return '<ellipse cx="100" cy="100" rx="78" ry="8" fill="#0002"/><rect x="26" y="54" width="90" height="26" rx="13" fill="'+a+'"/><circle cx="114" cy="67" r="10" fill="'+b+'"/><rect x="40" y="26" width="90" height="26" rx="13" fill="'+a+'"/><circle cx="128" cy="39" r="10" fill="'+b+'"/><ellipse cx="158" cy="84" rx="22" ry="9" fill="#fff"/><ellipse cx="158" cy="82" rx="16" ry="6" fill="#7a3b2e"/>'},
cup:function(a,b){return '<ellipse cx="100" cy="108" rx="36" ry="5" fill="#0002"/><path d="M70 28h60l-8 72q-1 6-8 6H86q-7 0-8-6z" fill="#fff7" stroke="#fff" stroke-width="2"/><path d="M74 52h52l-4 48q-1 6-8 6H86q-7 0-8-6z" fill="'+a+'"/><path d="M72 36h56l-2 16H74z" fill="'+b+'"/><path d="M112 12l8 42" stroke="#e76f51" stroke-width="4" stroke-linecap="round"/>'},
dessert:function(a,b){return '<ellipse cx="100" cy="108" rx="46" ry="5" fill="#0002"/><path d="M50 46H150A50 50 0 0 1 50 46Z" fill="#fff8"/><circle cx="78" cy="68" r="9" fill="'+a+'"/><circle cx="100" cy="76" r="9" fill="'+b+'"/><circle cx="122" cy="68" r="9" fill="'+a+'"/><circle cx="90" cy="58" r="7" fill="'+b+'"/><circle cx="112" cy="58" r="7" fill="'+a+'"/><path d="M50 46H150A50 50 0 0 1 50 46Z" fill="none" stroke="#fff" stroke-width="3"/><path d="M150 12l-22 34" stroke="#c9a46b" stroke-width="4" stroke-linecap="round"/>'},
pancake:function(a,b){return '<ellipse cx="100" cy="100" rx="76" ry="8" fill="#0002"/><ellipse cx="100" cy="86" rx="78" ry="16" fill="#fff"/><path d="M32 84Q100 2 168 84Z" fill="'+a+'"/><path d="M60 78q8-26 22-40M96 78q0-28 6-48M132 78q-6-24-20-40" stroke="#0002" stroke-width="3" fill="none" stroke-linecap="round"/><path d="M36 84q64-16 128 0" stroke="'+b+'" stroke-width="8" fill="none" stroke-linecap="round"/>'},
fish:function(a,b){return '<ellipse cx="100" cy="98" rx="82" ry="10" fill="#0002"/><ellipse cx="100" cy="72" rx="82" ry="24" fill="#fff"/><ellipse cx="92" cy="68" rx="58" ry="22" fill="'+a+'"/><path d="M146 68l34-20v40z" fill="'+a+'"/><circle cx="58" cy="62" r="4" fill="#222"/><path d="M76 52q10 16 0 32M96 50q10 18 0 36M116 52q10 16 0 32" stroke="#0002" stroke-width="3" fill="none"/><path d="M70 48q24-8 48 0" stroke="'+b+'" stroke-width="6" fill="none" stroke-linecap="round"/>'}
};
var M={"Phở Hà Nội":["soup","#e8b86d","#7a3b2e"],"Bún riêu cua":["soup","#e0643a","#f5d36b"],"Bún bò Huế":["soup","#d9532b","#8b3a2b"],"Mì Quảng":["soup","#f2c14e","#c0392b"],"Cao lầu Hội An":["soup","#e9c46a","#8b5a2b"],"Hủ tiếu Nam Vang":["soup","#f1dca7","#e07a5f"],"Bún mắm":["soup","#b9895a","#e07a5f"],"Canh chua cá":["soup","#f4a259","#6a994e"],
"Bún chả":["plate","#f3e9d2","#6b3e26"],"Cốm làng Vòng":["plate","#9bc53d","#6a994e"],"Gà luộc, xôi gấc":["plate","#d62828","#f6e7c1"],"Cơm gà Tam Kỳ":["plate","#f6d55c","#f1f1f1"],"Cơm tấm Sài Gòn":["plate","#f8f4e8","#8b4a2b"],"Xôi các loại":["plate","#f4d35e","#e76f51"],"Gỏi đu đủ, gỏi ngó sen":["plate","#f4a261","#6a994e"],"Bò lá lốt":["plate","#5a8f3d","#8b4a2b"],"Nem lụi":["plate","#c8643b","#6a994e"],"Ăn vặt vỉa hè":["plate","#e9c46a","#d62828"],
"Bánh mì":["bread","#e76f51","#f6d365"],
"Gỏi cuốn":["roll","#f1f1ea","#e76f51"],"Nem rán":["roll","#d98324","#f1d9a5"],"Bánh cuốn Thanh Trì":["roll","#f6f1e6","#c9b79c"],
"Cà phê trứng":["cup","#4a2c1a","#f6d365"],"Sinh tố, nước mía":["cup","#9bc53d","#f1f7d8"],"Chè sen, trà sen Tây Hồ":["cup","#e7c9a9","#9bc53d"],
"Chè":["dessert","#e76f51","#f6d365"],"Chè ba màu, sâm bổ lượng":["dessert","#d62828","#f4d35e"],"Chuối chiên, bánh chuối nướng":["dessert","#f4a261","#f6d365"],
"Bánh xèo miền Tây":["pancake","#f2b632","#6a994e"],"Bánh bèo, nậm, lọc":["pancake","#f6efe0","#e76f51"],"Bánh bột lọc":["pancake","#f4c7a1","#e76f51"],
"Chả cá Lã Vọng":["fish","#e9a23b","#6a994e"],"Cá lóc nướng trui":["fish","#8a6a4b","#6a994e"]};
document.querySelectorAll('.card').forEach(function(c){
  var h=c.querySelector('h3'),e=c.querySelector('.e'),m=h&&M[h.textContent];
  if(e&&m&&P[m[0]]){e.innerHTML='<svg viewBox="0 0 200 120" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="'+h.textContent+'">'+P[m[0]](m[1],m[2])+'</svg>';}
});
document.querySelectorAll('.card').forEach(function(c){
  if(c.querySelector('h3')&&c.querySelector('.e')){c.classList.add('click');c.tabIndex=0;c.addEventListener('click',function(){openDish(c)});c.addEventListener('keydown',function(ev){if(ev.key==='Enter')openDish(c)});}
});
document.querySelectorAll('.city li').forEach(function(li){
  var b=li.querySelector('b').textContent,a=li.textContent.split('·').pop().trim(),city=li.closest('.city').querySelector('h3').textContent.replace(/[^\p{L}\s&.]/gu,'').trim();
  var l=document.createElement('a');l.textContent='📍 Bản đồ';l.target='_blank';l.rel='noopener';
  l.href='https://www.google.com/maps/search/?api=1&query='+encodeURIComponent(b+' '+a);li.appendChild(l);
});
document.getElementById('cl').addEventListener('click',closeD);
ov.addEventListener('click',function(ev){if(ev.target===ov)closeD()});
document.addEventListener('keydown',function(ev){if(ev.key==='Escape')closeD()});
</script>
</body>
</html>
