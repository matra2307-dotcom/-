<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Замовлення проєктування меблів</title>
<meta name="description" content="Проєктування та виготовлення меблів на замовлення. Індивідуальний дизайн під ваш інтер'єр.">
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
  body { font-family: 'Roboto', sans-serif; margin:0; padding:0; background:#f4f4f4; }
  header { background:#4CAF50; color:white; text-align:center; padding:40px 20px; }
  header h1 { margin:0; }
  main { max-width:1200px; margin:20px auto; padding:0 20px; }
  .gallery { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; margin-bottom:40px; }
  .gallery img { width:100%; border-radius:10px; cursor:pointer; transition:transform 0.3s; }
  .gallery img:hover { transform:scale(1.05); }
  .form-container { background:white; padding:30px; border-radius:10px; box-shadow:0 5px 15px rgba(0,0,0,0.1); }
  .form-container h2 { margin-top:0; margin-bottom:20px; color:#333; }
  form { display:flex; flex-direction:column; gap:15px; }
  input, textarea, select, button { padding:12px; font-size:16px; border-radius:5px; border:1px solid #ccc; width:100%; }
  button { background:#4CAF50; color:white; border:none; cursor:pointer; font-weight:bold; transition:0.3s; }
  button:hover { background:#45a049; }
  .price { font-weight:bold; color:#4CAF50; font-size:18px; margin-top:5px; }
  footer { text-align:center; padding:20px; background:#333; color:white; margin-top:40px; }

  /* Лайтбокс */
  .lightbox { 
    position:fixed; top:0; left:0; width:100%; height:100%; 
    background:rgba(0,0,0,0.8); display:none; justify-content:center; align-items:center; 
    z-index:1000; opacity:0; transition:opacity 0.3s ease;
  }
  .lightbox.show { display:flex; opacity:1; }
  .lightbox img { max-width:90%; max-height:90%; border-radius:10px; }

  /* Мобільна адаптація */
  @media (max-width:600px) {
    header { padding:20px 10px; }
    .form-container { padding:20px; }
  }
</style>
</head>
<body>

<header>
  <h1>Проєктування меблів на замовлення</h1>
  <p>Створюємо унікальні меблі під ваш інтер'єр</p>
</header>

<main>

  <!-- Галерея -->
  <section class="gallery">
    <img src="https://via.placeholder.com/400x300.png?text=Дизайн+1" alt="Дизайн меблів у сучасному стилі">
    <img src="https://via.placeholder.com/400x300.png?text=Дизайн+2" alt="Дизайн меблів з дерева">
    <img src="https://via.placeholder.com/400x300.png?text=Дизайн+3" alt="Металеві меблі в інтер'єрі">
    <img src="https://via.placeholder.com/400x300.png?text=Дизайн+4" alt="Комбіновані меблі для дому">
  </section>

  <!-- Форма замовлення -->
  <section class="form-container">
    <h2>Замовити проєктування</h2>
    <!-- ✅ Тестовий Formspree ID вставлений -->
    <form id="orderForm" action="https://formspree.io/f/mzzpkkky" method="POST">
      <input type="text" name="name" placeholder="Ваше ім'я" required>
      <input type="email" name="email" placeholder="Ваш email" required>
      <input type="tel" name="phone" placeholder="Телефон" required pattern="\+?[0-9\s\-]{7,15}">
      <textarea name="details" placeholder="Опишіть ваші побажання" rows="4" required></textarea>
      <select name="material" id="material" required>
        <option value="">Оберіть матеріал меблів</option>
        <option value="дерево" data-price="2000">Дерево</option>
        <option value="метал" data-price="2500">Метал</option>
        <option value="комбінований" data-price="3000">Комбінований</option>
      </select>
      <p>Вартість: <span class="price" id="price">0 грн</span></p>
      <button type="submit">Замовити</button>
    </form>
  </section>

</main>

<!-- Лайтбокс -->
<div class="lightbox" id="lightbox">
  <img src="" alt="Меблі">
</div>

<footer>
  © 2025 Меблевий Дизайн. Всі права захищені.
</footer>

<script>
  // Лайтбокс
  const galleryImages = document.querySelectorAll('.gallery img');
  const lightbox = document.getElementById('lightbox');
  const lightboxImg = lightbox.querySelector('img');

  galleryImages.forEach(img => {
    img.addEventListener('click', () => {
      lightbox.classList.add('show');
      lightboxImg.src = img.src;
      lightboxImg.alt = img.alt;
    });
  });

  lightbox.addEventListener('click', () => {
    lightbox.classList.remove('show');
  });

  // Розрахунок вартості
  const materialSelect = document.getElementById('material');
  const priceDisplay = document.getElementById('price');

  materialSelect.addEventListener('change', () => {
    const selected = materialSelect.options[materialSelect.selectedIndex];
    const price = selected.getAttribute('data-price') || 0;
    priceDisplay.textContent = price + ' грн';
  });
</script>

</body>
</html>
