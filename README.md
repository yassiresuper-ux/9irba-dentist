# 9irba-dentist<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عيادة الأسنان المتقدمة</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; color: #333; text-align: center; }
        header { background-color: #007bff; color: white; padding: 30px; }
        .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 20px; max-width: 1200px; margin: auto; }
        .gallery img { width: 100%; height: 200px; object-fit: cover; border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); transition: transform 0.3s; }
        .gallery img:hover { transform: scale(1.05); }
        footer { background-color: #007bff; color: white; padding: 10px; margin-top: 20px; }
        form { background-color: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); max-width: 400px; margin: 20px auto; }
        input, button { display: block; width: 100%; margin: 10px 0; padding: 10px; }
        button { background-color: #007bff; color: white; border: none; cursor: pointer; }
        button:hover { background-color: #0056b3; }
    </style>
</head>
<body>
    <header>
        <h1>عيادة الأسنان المتقدمة</h1>
        <p>رعاية أسنانك بأحدث التقنيات – استمتع بمعرض صورنا</p>
    </header>
    
    <!-- معرض صور الأسنان -->
    <section>
        <h2>معرض صور الأسنان</h2>
        <div class="gallery">
            <!-- الصور السابقة -->
          
         
            
          
            <img src="https://images.unsplash.com/photo-1609840114035-3c981b782dfe?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80" alt="فحص الأسنان">
         
            <!-- الصور الجديدة المضافة -->
            <img src="https://i.pinimg.com/736x/a0/a2/61/a0a2615eac7c8169a8f9ef0ff462a6ca.jpg" alt="صورة أسنان 1">
            <img src="https://i.pinimg.com/736x/29/26/21/292621ac3b7d0859dd4f4aaa6c63b96b.jpg" alt="صورة أسنان 2">
            <img src="https://i.pinimg.com/736x/03/7f/27/037f27565405d72342097475d359c04e.jpg" alt="صورة أسنان 3">
            <img src="https://i.pinimg.com/736x/64/f9/3b/64f93bf49c9cabbef02a2980d05649b0.jpg" alt="صورة أسنان 4">
            <img src="https://i.pinimg.com/736x/42/b6/aa/42b6aa13b4235521d173153b314bd39d.jpg" alt="صورة أسنان 5">
            <img src="https://i.pinimg.com/1200x/76/7e/4f/767e4f6fd41886178541cb9a999c00d2.jpg" alt="صورة أسنان 6">
        </div>
        
        <!-- نموذج بسيط للحجز -->
        <h3>احجز موعداً</h3>
        <form id="quickBookingForm">
            <input type="text" placeholder="اسمك" required>
            <input type="email" placeholder="بريدك الإلكتروني" required>
            <input type="tel" placeholder="رقم الهاتف" required>
            <button type="submit">احجز</button>
        </form>
    </section>
    
    <footer>
        <p>&copy; 2023 عيادة الأسنان المتقدمة. الهاتف: 0699002745</p>
    </footer>
    
    <script>
        // معالجة نموذج الحجز (بسيط)
        document.getElementById('quickBookingForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('تم إرسال طلبك! سنتصل بك قريباً. (هذا نموذج تجريبي)');
            this.reset();
        });
    </script>
</body>
</html>
