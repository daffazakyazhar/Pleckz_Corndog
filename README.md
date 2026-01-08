
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pleckz Corndog - Fast Food E-commerce</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      box-sizing: border-box;
    }
    
    .product-card {
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    
    .product-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }
    
    .product-image {
      width: 100%;
      height: 320px;
      object-fit: cover;
      border-radius: 12px;
      margin-bottom: 16px;
    }
    
    .fade-in {
      animation: fadeIn 0.5s ease-in;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .chat-bubble {
      animation: slideUp 0.3s ease-out;
    }

    @keyframes slideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .pulse {
      animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
    }

    @keyframes pulse {
      0%, 100% {
        opacity: 1;
      }
      50% {
        opacity: .5;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app" class="w-full h-full overflow-auto"></div>
  <script>
    const defaultConfig = {
      background_color: "#FFF5E6",
      surface_color: "#FFFFFF",
      text_color: "#2D1810",
      primary_action_color: "#FF6B35",
      secondary_action_color: "#4A90E2",
      font_family: "Arial",
      font_size: 16,
      brand_name: "Pleckz Corndog",
      tagline: "Delicious Corndogs Delivered Fast",
      welcome_message: "Welcome Back!",
      checkout_title: "Complete Your Order"
    };

    let config = { ...defaultConfig };
    let currentView = 'login';
    let cart = [];
    let user = null;
    let orderStatus = null;
    let chatOpen = false;
    let chatMessages = [];
    let searchQuery = "";
    let showPrivacyPolicy = false;
    let loginCaptcha = null;
    let registerCaptcha = null;

    const captchaQuestions = [
      { question: "Berapa hasil dari 5 + 3?", answer: "8" },
      { question: "Berapa hasil dari 10 - 4?", answer: "6" },
      { question: "Berapa hasil dari 2 x 6?", answer: "12" },
      { question: "Berapa hasil dari 15 ÷ 3?", answer: "5" },
      { question: "Berapa hasil dari 7 + 2?", answer: "9" },
      { question: "Berapa hasil dari 20 - 8?", answer: "12" },
      { question: "Berapa hasil dari 3 x 4?", answer: "12" },
      { question: "Berapa hasil dari 18 ÷ 2?", answer: "9" }
    ];

    function generateCaptcha() {
      return captchaQuestions[Math.floor(Math.random() * captchaQuestions.length)];
    }

    function handleLoginCaptchaChange() {
      const checkbox = document.getElementById('loginRobotVerify');
      const questionDiv = document.getElementById('loginCaptchaQuestion');
      const submitBtn = document.getElementById('loginSubmitBtn');
      
      if (checkbox.checked) {
        loginCaptcha = generateCaptcha();
        questionDiv.style.display = 'block';
        document.getElementById('loginCaptchaQuestionText').textContent = loginCaptcha.question;
        
        const answerInput = document.getElementById('loginCaptchaAnswer');
        answerInput.value = '';
        answerInput.oninput = function() {
          if (answerInput.value.trim() === loginCaptcha.answer) {
            submitBtn.disabled = false;
            submitBtn.style.opacity = '1';
            submitBtn.style.cursor = 'pointer';
            submitBtn.classList.add('hover:opacity-90');
          } else {
            submitBtn.disabled = true;
            submitBtn.style.opacity = '0.5';
            submitBtn.style.cursor = 'not-allowed';
            submitBtn.classList.remove('hover:opacity-90');
          }
        };
      } else {
        questionDiv.style.display = 'none';
        submitBtn.disabled = true;
        submitBtn.style.opacity = '0.5';
        submitBtn.style.cursor = 'not-allowed';
        submitBtn.classList.remove('hover:opacity-90');
      }
    }

    function handleRegisterCaptchaChange() {
      const checkbox = document.getElementById('registerRobotVerify');
      const questionDiv = document.getElementById('registerCaptchaQuestion');
      const submitBtn = document.getElementById('registerSubmitBtn');
      
      if (checkbox.checked) {
        registerCaptcha = generateCaptcha();
        questionDiv.style.display = 'block';
        document.getElementById('registerCaptchaQuestionText').textContent = registerCaptcha.question;
        
        const answerInput = document.getElementById('registerCaptchaAnswer');
        answerInput.value = '';
        answerInput.oninput = function() {
          if (answerInput.value.trim() === registerCaptcha.answer) {
            submitBtn.disabled = false;
            submitBtn.style.opacity = '1';
            submitBtn.style.cursor = 'pointer';
            submitBtn.classList.add('hover:opacity-90');
          } else {
            submitBtn.disabled = true;
            submitBtn.style.opacity = '0.5';
            submitBtn.style.cursor = 'not-allowed';
            submitBtn.classList.remove('hover:opacity-90');
          }
        };
      } else {
        questionDiv.style.display = 'none';
        submitBtn.disabled = true;
        submitBtn.style.opacity = '0.5';
        submitBtn.style.cursor = 'not-allowed';
        submitBtn.classList.remove('hover:opacity-90');
      }
    }

    const products = [
      { id: 1, name: "Corndog", price: 15000, description: "Classic corndog dengan lapisan renyah", emoji: "🌭", cookTime: 8, image: "https://i.pinimg.com/1200x/64/b3/67/64b3671e1d6a851ac5b237d22369f42f.jpg" },
      { id: 2, name: "Corndog Mozzarella", price: 18000, description: "Corndog isi keju mozzarella yang meleleh", emoji: "🧀", cookTime: 10, image: "https://i.pinimg.com/736x/2b/64/0b/2b640bdfe19cf631465bf5a26a83faac.jpg" },
      { id: 3, name: "Sotang", price: 17000, description: "Sosis kentang lezat dan gurih", emoji: "🥔", cookTime: 9, image: "https://img.cdn4dd.com/p/fit=cover,width=300,height=300,format=auto,quality=90/media/photosV2/d8a3e08a-5079-464f-a89f-4be6a0d04133-retina-large.jpg" },
      { id: 4, name: "Beef Burger", price: 25000, description: "Burger daging sapi juicy dengan topping segar", emoji: "🍔", cookTime: 12, image: "https://i.pinimg.com/1200x/7e/75/5c/7e755c9bbc41e63d49dee3e88d3c5c64.jpg" },
      { id: 5, name: "Chicken Burger", price: 22000, description: "Burger ayam crispy yang lezat", emoji: "🍗", cookTime: 11, image: "https://i.pinimg.com/1200x/cf/3a/c2/cf3ac2ff53fd783f7139e249aac88a98.jpg" },
      { id: 6, name: "Hot Dog", price: 16000, description: "Hot dog klasik dengan sosis berkualitas", emoji: "🌭", cookTime: 8, image: "https://i.pinimg.com/1200x/dc/e2/e0/dce2e0fcb36985c074198d56d9778bf8.jpg" },
      { id: 7, name: "French Fries", price: 12000, description: "Kentang goreng renyah keemasan", emoji: "🍟", cookTime: 7, image: "https://i.pinimg.com/736x/dc/46/b8/dc46b89e8b4c55101158f14f2f1ab400.jpg" },
      { id: 8, name: "Matcha Milk", price: 18000, description: "Susu matcha creamy dan segar", emoji: "🍵", cookTime: 5, image: "https://i.pinimg.com/736x/cd/c1/4e/cdc14ed21cb89833a5256fc4624878a3.jpg" },
      { id: 9, name: "Ice Tea", price: 8000, description: "Es teh segar dan manis", emoji: "🧊", cookTime: 4, image: "https://i.pinimg.com/736x/f0/a9/51/f0a951781a04d783118554af8a5686b4.jpg" },
      { id: 10, name: "Lemon Tea", price: 10000, description: "Teh lemon segar dan asam manis", emoji: "🍋", cookTime: 4, image: "https://i.pinimg.com/736x/7e/1f/ec/7e1fec547c7089b433e3ebcedf5cbe81.jpg" },
      { id: 11, name: "Milo", price: 12000, description: "Minuman Milo hangat atau dingin", emoji: "🥤", cookTime: 5, image: "https://i.pinimg.com/736x/c9/35/82/c9358261f45f1d25a8975a26a10de350.jpg" },
      { id: 12, name: "Air Mineral", price: 5000, description: "Air mineral segar dan menyehatkan", emoji: "💧", cookTime: 2, image: "https://i.pinimg.com/736x/f1/c5/7d/f1c57d6b8f5d22566e04d971ddea2168.jpg" }
    ];

    function aiSearch(query) {
      if (!query) return products;
      
      const lowerQuery = query.toLowerCase();
      return products.filter(p => 
        p.name.toLowerCase().includes(lowerQuery) || 
        p.description.toLowerCase().includes(lowerQuery)
      );
    }

    function aiChatbot(message) {
      const lowerMsg = message.toLowerCase();
      
      if (lowerMsg.includes('halo') || lowerMsg.includes('hi') || lowerMsg.includes('hai')) {
        return "Halo! 👋 Selamat datang di Pleckz Corndog! Ada yang bisa saya bantu?";
      }
      
      if (lowerMsg.includes('menu') || lowerMsg.includes('produk')) {
        return "Kami punya 12 menu: Corndog, Corndog Mozzarella, Sotang, Beef Burger, Chicken Burger, Hot Dog, French Fries, Matcha Milk, Ice Tea, Lemon Tea, Milo, dan Air Mineral. Mau saya rekomendasikan yang mana?";
      }
      
      if (lowerMsg.includes('rekomendasi') || lowerMsg.includes('enak')) {
        return "Saya rekomendasikan Corndog Mozzarella! 🧀 Isinya mozzarella cheese yang meleleh, sangat populer! Atau Beef Burger yang juicy!";
      }
      
      if (lowerMsg.includes('harga')) {
        return "Harga kami mulai dari Rp 5.000 untuk Air Mineral hingga Rp 25.000 untuk Beef Burger. Semuanya fresh dan berkualitas!";
      }
      
      if (lowerMsg.includes('waktu') || lowerMsg.includes('lama') || lowerMsg.includes('siap')) {
        return "Waktu memasak bervariasi 2-12 menit tergantung menu. Setelah itu langsung dikirim!";
      }
      
      if (lowerMsg.includes('kirim') || lowerMsg.includes('delivery') || lowerMsg.includes('ongkir')) {
        return "Biaya pengiriman flat Rp 10.000 ke seluruh area. Estimasi pengiriman 20-30 menit setelah corndog selesai dimasak! 🚚";
      }
      
      if (lowerMsg.includes('order') || lowerMsg.includes('pesan') || lowerMsg.includes('beli')) {
        return "Untuk order, tinggal pilih menu yang Anda suka, klik tombol Tambah, lalu ke Keranjang untuk checkout. Mudah kan? 😊";
      }
      
      return "Maaf, saya belum mengerti pertanyaan Anda. Coba tanya tentang menu, harga, waktu masak, atau pengiriman ya! 😊";
    }

    function getCookingTimeAI(productId) {
      const product = products.find(p => p.id === productId);
      if (!product) return null;
      
      return {
        name: product.name,
        cookTime: product.cookTime,
        message: `${product.emoji} ${product.name} membutuhkan waktu ${product.cookTime} menit untuk dimasak hingga matang sempurna dan siap disajikan!`
      };
    }

    function renderLoginPage() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      
      return `
        <div class="w-full h-full flex items-center justify-center p-6" style="background-color: ${config.background_color}; font-family: ${fontStack};">
          <div class="w-full max-w-md">
            <div class="text-center mb-8">
              <div style="font-size: ${baseSize * 2.5}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 8px;">
                ${config.brand_name}
              </div>
              <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.7;">
                ${config.tagline}
              </p>
            </div>

            <div class="p-8 rounded-2xl shadow-xl" style="background-color: ${config.surface_color};">
              <h2 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 24px;">
                Login ke Akun
              </h2>
              
              <form id="loginForm" onsubmit="handleLogin(event)">
                <div class="mb-4">
                  <label for="loginEmail" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Email
                  </label>
                  <input 
                    type="email" 
                    id="loginEmail" 
                    required
                    placeholder="nama@email.com"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4">
                  <label for="loginPassword" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Password
                  </label>
                  <input 
                    type="password" 
                    id="loginPassword" 
                    required
                    placeholder="Masukkan password"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4 flex items-start gap-3">
                  <input 
                    type="checkbox" 
                    id="loginPrivacyAccept" 
                    required
                    class="mt-1"
                    style="width: 18px; height: 18px; cursor: pointer;"
                  >
                  <label for="loginPrivacyAccept" style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; cursor: pointer;">
                    Saya menyetujui 
                    <button 
                      type="button"
                      onclick="showPrivacyPolicyModal()"
                      class="font-semibold hover:underline"
                      style="color: ${config.secondary_action_color};"
                    >
                      Privacy Policy
                    </button>
                    dan Syarat & Ketentuan
                  </label>
                </div>

                <div class="mb-6 p-4 rounded-lg border-2" style="border-color: ${config.primary_action_color}; border-opacity: 0.3; background-color: ${config.background_color};">
                  <div class="flex items-center gap-3 mb-3">
                    <input 
                      type="checkbox" 
                      id="loginRobotVerify" 
                      required
                      onchange="handleLoginCaptchaChange()"
                      style="width: 20px; height: 20px; cursor: pointer;"
                    >
                    <label for="loginRobotVerify" style="font-size: ${baseSize}px; color: ${config.text_color}; font-weight: 600; cursor: pointer;">
                      Saya bukan robot
                    </label>
                    <div style="margin-left: auto;">
                      <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
                        <rect width="32" height="32" rx="4" fill="${config.surface_color}"/>
                        <path d="M16 8C11.6 8 8 11.6 8 16C8 20.4 11.6 24 16 24C20.4 24 24 20.4 24 16C24 11.6 20.4 8 16 8ZM14 19L10 15L11.4 13.6L14 16.2L20.6 9.6L22 11L14 19Z" fill="${config.primary_action_color}"/>
                      </svg>
                    </div>
                  </div>
                  <div id="loginCaptchaQuestion" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: none;">
                    <p class="mb-2 font-semibold">Verifikasi: <span id="loginCaptchaQuestionText"></span></p>
                    <input 
                      type="text" 
                      id="loginCaptchaAnswer" 
                      placeholder="Masukkan jawaban"
                      class="w-full px-3 py-2 rounded-lg border-2 focus:outline-none"
                      style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize * 0.9}px; font-family: ${fontStack};"
                    >
                  </div>
                </div>

                <button 
                  type="submit"
                  id="loginSubmitBtn"
                  disabled
                  class="w-full py-3 rounded-lg font-semibold transition-all"
                  style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize}px; font-family: ${fontStack}; opacity: 0.5; cursor: not-allowed;"
                >
                  Masuk
                </button>
              </form>

              <div class="text-center mt-6">
                <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color};">
                  Belum punya akun? 
                  <button 
                    onclick="switchToRegister()"
                    class="font-semibold hover:underline"
                    style="color: ${config.secondary_action_color};"
                  >
                    Daftar di sini
                  </button>
                </p>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    function renderRegisterPage() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      
      return `
        <div class="w-full h-full flex items-center justify-center p-6" style="background-color: ${config.background_color}; font-family: ${fontStack};">
          <div class="w-full max-w-md">
            <div class="text-center mb-8">
              <div style="font-size: ${baseSize * 2.5}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 8px;">
                ${config.brand_name}
              </div>
              <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.7;">
                ${config.tagline}
              </p>
            </div>

            <div class="p-8 rounded-2xl shadow-xl" style="background-color: ${config.surface_color};">
              <h2 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 24px;">
                Daftar Akun Baru
              </h2>
              
              <form id="registerForm" onsubmit="handleRegister(event)">
                <div class="mb-4">
                  <label for="registerName" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Nama Lengkap
                  </label>
                  <input 
                    type="text" 
                    id="registerName" 
                    required
                    placeholder="Nama lengkap Anda"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4">
                  <label for="registerEmail" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Email
                  </label>
                  <input 
                    type="email" 
                    id="registerEmail" 
                    required
                    placeholder="nama@email.com"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4">
                  <label for="registerPhone" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Nomor Telepon
                  </label>
                  <input 
                    type="tel" 
                    id="registerPhone" 
                    required
                    placeholder="08xxxxxxxxxx"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4">
                  <label for="registerPassword" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                    Password
                  </label>
                  <input 
                    type="password" 
                    id="registerPassword" 
                    required
                    placeholder="Minimal 6 karakter"
                    class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none focus:border-opacity-100 transition-colors"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                  >
                </div>

                <div class="mb-4 flex items-start gap-3">
                  <input 
                    type="checkbox" 
                    id="registerPrivacyAccept" 
                    required
                    class="mt-1"
                    style="width: 18px; height: 18px; cursor: pointer;"
                  >
                  <label for="registerPrivacyAccept" style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; cursor: pointer;">
                    Saya menyetujui 
                    <button 
                      type="button"
                      onclick="showPrivacyPolicyModal()"
                      class="font-semibold hover:underline"
                      style="color: ${config.secondary_action_color};"
                    >
                      Privacy Policy
                    </button>
                    dan Syarat & Ketentuan
                  </label>
                </div>

                <div class="mb-6 p-4 rounded-lg border-2" style="border-color: ${config.primary_action_color}; border-opacity: 0.3; background-color: ${config.background_color};">
                  <div class="flex items-center gap-3 mb-3">
                    <input 
                      type="checkbox" 
                      id="registerRobotVerify" 
                      required
                      onchange="handleRegisterCaptchaChange()"
                      style="width: 20px; height: 20px; cursor: pointer;"
                    >
                    <label for="registerRobotVerify" style="font-size: ${baseSize}px; color: ${config.text_color}; font-weight: 600; cursor: pointer;">
                      Saya bukan robot
                    </label>
                    <div style="margin-left: auto;">
                      <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
                        <rect width="32" height="32" rx="4" fill="${config.surface_color}"/>
                        <path d="M16 8C11.6 8 8 11.6 8 16C8 20.4 11.6 24 16 24C20.4 24 24 20.4 24 16C24 11.6 20.4 8 16 8ZM14 19L10 15L11.4 13.6L14 16.2L20.6 9.6L22 11L14 19Z" fill="${config.primary_action_color}"/>
                      </svg>
                    </div>
                  </div>
                  <div id="registerCaptchaQuestion" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: none;">
                    <p class="mb-2 font-semibold">Verifikasi: <span id="registerCaptchaQuestionText"></span></p>
                    <input 
                      type="text" 
                      id="registerCaptchaAnswer" 
                      placeholder="Masukkan jawaban"
                      class="w-full px-3 py-2 rounded-lg border-2 focus:outline-none"
                      style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize * 0.9}px; font-family: ${fontStack};"
                    >
                  </div>
                </div>

                <button 
                  type="submit"
                  id="registerSubmitBtn"
                  disabled
                  class="w-full py-3 rounded-lg font-semibold transition-all"
                  style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize}px; font-family: ${fontStack}; opacity: 0.5; cursor: not-allowed;"
                >
                  Daftar Sekarang
                </button>
              </form>

              <div class="text-center mt-6">
                <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color};">
                  Sudah punya akun? 
                  <button 
                    onclick="switchToLogin()"
                    class="font-semibold hover:underline"
                    style="color: ${config.secondary_action_color};"
                  >
                    Login di sini
                  </button>
                </p>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    function renderHomePage() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      const cartCount = cart.reduce((sum, item) => sum + item.quantity, 0);
      const filteredProducts = aiSearch(searchQuery);
      
      return `
        <div class="w-full h-full" style="background-color: ${config.background_color}; font-family: ${fontStack};">
          <header class="sticky top-0 z-50 shadow-md" style="background-color: ${config.surface_color};">
            <div class="max-w-7xl mx-auto px-6 py-4">
              <div class="flex justify-between items-center mb-4">
                <div>
                  <h1 style="font-size: ${baseSize * 1.8}px; font-weight: bold; color: ${config.text_color};">
                    ${config.brand_name}
                  </h1>
                  <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; opacity: 0.7;">
                    ${config.welcome_message}${user ? ', ' + user.name : ''}
                  </p>
                </div>
                <div class="flex items-center gap-4">
                  ${orderStatus ? `
                    <button 
                      onclick="viewOrderTracking()"
                      class="px-4 py-2 rounded-lg font-semibold transition-all hover:opacity-90"
                      style="background-color: #10B981; color: white; font-size: ${baseSize * 0.9}px;"
                    >
                      🚚 Track Order
                    </button>
                  ` : ''}
                  <button 
                    onclick="viewCart()"
                    class="relative px-6 py-2 rounded-lg font-semibold transition-all hover:opacity-90"
                    style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
                  >
                    🛒 Keranjang
                    ${cartCount > 0 ? `<span class="absolute -top-2 -right-2 px-2 py-1 rounded-full text-xs font-bold" style="background-color: ${config.secondary_action_color}; color: white;">${cartCount}</span>` : ''}
                  </button>
                  <button 
                    onclick="logout()"
                    class="px-4 py-2 rounded-lg font-semibold transition-all hover:opacity-90"
                    style="background-color: ${config.secondary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
                  >
                    Keluar
                  </button>
                </div>
              </div>
              
              <div class="relative">
                <input 
                  type="text" 
                  id="searchInput"
                  placeholder="🔍 AI Search: Cari menu corndog..."
                  value="${searchQuery}"
                  oninput="handleSearch(this.value)"
                  class="w-full px-4 py-3 pr-12 rounded-lg border-2 focus:outline-none"
                  style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                >
                ${searchQuery ? `
                  <button 
                    onclick="clearSearch()"
                    class="absolute right-3 top-1/2 transform -translate-y-1/2 px-3 py-1 rounded"
                    style="background-color: ${config.secondary_action_color}; color: white; font-size: ${baseSize * 0.8}px;"
                  >
                    ✕
                  </button>
                ` : ''}
              </div>
            </div>
          </header>

          <main class="max-w-7xl mx-auto px-6 py-8">
            <div class="mb-8 text-center">
              <h2 style="font-size: ${baseSize * 2}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 12px;">
                ${searchQuery ? 'Hasil Pencarian' : 'Menu Corndog Kami'}
              </h2>
              <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.8;">
                ${searchQuery ? `Menampilkan ${filteredProducts.length} hasil untuk "${searchQuery}"` : 'Pilih corndog favorit Anda dan tambahkan ke keranjang'}
              </p>
            </div>

            ${filteredProducts.length === 0 ? `
              <div class="text-center py-16">
                <span style="font-size: ${baseSize * 4}px;">🔍</span>
                <h3 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; margin-top: 16px;">
                  Produk tidak ditemukan
                </h3>
                <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.7; margin-top: 8px;">
                  Coba kata kunci lain atau gunakan AI Chatbot untuk bantuan!
                </p>
              </div>
            ` : `
              <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                ${filteredProducts.map(product => `
                  <div class="product-card p-6 rounded-xl shadow-lg" style="background-color: ${config.surface_color};">
                    <img 
                      src="${product.image}" 
                      alt="${product.name}"
                      class="product-image"
                      onerror="this.src=''; this.alt='Gambar gagal dimuat'; this.style.display='none';"
                    >
                    <h3 style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 8px;">
                      ${product.emoji} ${product.name}
                    </h3>
                    <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; opacity: 0.7; margin-bottom: 12px;">
                      ${product.description}
                    </p>
                    <div class="mb-4 px-3 py-2 rounded-lg" style="background-color: ${config.background_color};">
                      <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; font-weight: 600;">
                        ⏱️ Waktu Masak: ${product.cookTime} menit
                      </p>
                    </div>
                    <div class="flex justify-between items-center">
                      <span style="font-size: ${baseSize * 1.4}px; font-weight: bold; color: ${config.primary_action_color};">
                        Rp ${product.price.toLocaleString('id-ID')}
                      </span>
                      <button 
                        onclick="addToCart(${product.id})"
                        class="px-4 py-2 rounded-lg font-semibold transition-all hover:opacity-90"
                        style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 0.85}px;"
                      >
                        + Tambah
                      </button>
                    </div>
                  </div>
                `).join('')}
              </div>
            `}
          </main>

          ${renderChatbot()}
        </div>
      `;
    }

    function renderChatbot() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      
      return `
        <div style="position: fixed; bottom: 24px; right: 24px; z-index: 1000;">
          ${chatOpen ? `
            <div class="chat-bubble" style="width: 350px; max-height: 500px; background-color: ${config.surface_color}; border-radius: 16px; box-shadow: 0 10px 40px rgba(0,0,0,0.2); margin-bottom: 16px; display: flex; flex-direction: column;">
              <div class="flex justify-between items-center px-4 py-3 border-b" style="border-color: ${config.text_color}; border-opacity: 0.1;">
                <div>
                  <h3 style="font-size: ${baseSize * 1.1}px; font-weight: bold; color: ${config.text_color}; font-family: ${fontStack};">
                    🤖 AI Assistant
                  </h3>
                  <p style="font-size: ${baseSize * 0.75}px; color: ${config.text_color}; opacity: 0.6;">
                    Online - Siap membantu
                  </p>
                </div>
                <button onclick="toggleChat()" style="font-size: ${baseSize * 1.2}px; color: ${config.text_color};">✕</button>
              </div>
              
              <div id="chatMessages" style="flex: 1; overflow-y: auto; padding: 16px; max-height: 300px; font-family: ${fontStack};">
                ${chatMessages.length === 0 ? `
                  <div class="text-center" style="padding: 20px;">
                    <span style="font-size: ${baseSize * 3}px;">🤖</span>
                    <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; margin-top: 12px;">
                      Hai! Saya AI Assistant. Tanya saya tentang menu, harga, waktu masak, atau pengiriman!
                    </p>
                  </div>
                ` : chatMessages.map((msg, idx) => `
                  <div style="margin-bottom: 12px; ${msg.isUser ? 'text-align: right;' : ''}" key="${idx}">
                    <div style="display: inline-block; padding: 10px 14px; border-radius: 12px; max-width: 80%; ${msg.isUser ? `background-color: ${config.primary_action_color}; color: white;` : `background-color: ${config.background_color}; color: ${config.text_color};`}">
                      <p style="font-size: ${baseSize * 0.9}px; margin: 0; font-family: ${fontStack};">
                        ${msg.text}
                      </p>
                    </div>
                  </div>
                `).join('')}
              </div>
              
              <form onsubmit="sendChatMessage(event)" class="p-3 border-t" style="border-color: ${config.text_color}; border-opacity: 0.1;">
                <div class="flex gap-2">
                  <input 
                    type="text" 
                    id="chatInput"
                    placeholder="Ketik pesan..."
                    required
                    class="flex-1 px-3 py-2 rounded-lg border focus:outline-none"
                    style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize * 0.9}px; font-family: ${fontStack};"
                  >
                  <button 
                    type="submit"
                    class="px-4 py-2 rounded-lg font-semibold"
                    style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
                  >
                    Kirim
                  </button>
                </div>
              </form>
            </div>
          ` : ''}
          
          <button 
            onclick="toggleChat()"
            class="rounded-full shadow-lg transition-all hover:scale-110"
            style="width: 60px; height: 60px; background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 1.5}px; border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; margin-left: auto;"
          >
            ${chatOpen ? '✕' : '💬'}
          </button>
        </div>
      `;
    }

    function renderCheckoutPage() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      const deliveryFee = 10000;
      const total = subtotal + deliveryFee;
      
      return `
        <div class="w-full h-full" style="background-color: ${config.background_color}; font-family: ${fontStack};">
          <header class="shadow-md" style="background-color: ${config.surface_color};">
            <div class="max-w-7xl mx-auto px-6 py-4 flex items-center gap-4">
              <button 
                onclick="backToHome()"
                class="px-4 py-2 rounded-lg transition-all hover:opacity-90"
                style="background-color: ${config.secondary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
              >
                ← Kembali
              </button>
              <h1 style="font-size: ${baseSize * 1.8}px; font-weight: bold; color: ${config.text_color};">
                ${config.checkout_title}
              </h1>
            </div>
          </header>

          <main class="max-w-4xl mx-auto px-6 py-8">
            ${cart.length === 0 ? `
              <div class="text-center py-16" style="background-color: ${config.surface_color}; border-radius: 16px;">
                <span style="font-size: ${baseSize * 4}px;">🛒</span>
                <h2 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; margin-top: 16px; margin-bottom: 8px;">
                  Keranjang Kosong
                </h2>
                <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.7;">
                  Belum ada produk di keranjang Anda
                </p>
              </div>
            ` : `
              <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2">
                  <div class="p-6 rounded-xl shadow-lg mb-6" style="background-color: ${config.surface_color};">
                    <h2 style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 20px;">
                      Produk di Keranjang
                    </h2>
                    
                    ${cart.map(item => `
                      <div class="flex items-center gap-4 py-4 border-b" style="border-color: ${config.text_color}; border-opacity: 0.1;">
                        <img 
                          src="${item.image}" 
                          alt="${item.name}"
                          style="width: 80px; height: 80px; object-fit: cover; border-radius: 8px;"
                          onerror="this.src=''; this.alt=''; this.style.display='none';"
                        >
                        <div class="flex-1">
                          <h3 style="font-size: ${baseSize * 1.1}px; font-weight: 600; color: ${config.text_color};">
                            ${item.name}
                          </h3>
                          <p style="font-size: ${baseSize * 0.9}px; color: ${config.primary_action_color}; font-weight: 600;">
                            Rp ${item.price.toLocaleString('id-ID')}
                          </p>
                          <p style="font-size: ${baseSize * 0.8}px; color: ${config.text_color}; opacity: 0.7;">
                            ⏱️ ${item.cookTime} menit waktu masak
                          </p>
                        </div>
                        <div class="flex items-center gap-3">
                          <button 
                            onclick="updateQuantity(${item.id}, ${item.quantity - 1})"
                            class="w-8 h-8 rounded-full flex items-center justify-center font-bold transition-all hover:opacity-90"
                            style="background-color: ${config.secondary_action_color}; color: white; font-size: ${baseSize}px;"
                          >
                            -
                          </button>
                          <span style="font-size: ${baseSize}px; font-weight: 600; color: ${config.text_color}; min-width: 24px; text-align: center;">
                            ${item.quantity}
                          </span>
                          <button 
                            onclick="updateQuantity(${item.id}, ${item.quantity + 1})"
                            class="w-8 h-8 rounded-full flex items-center justify-center font-bold transition-all hover:opacity-90"
                            style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize}px;"
                          >
                            +
                          </button>
                        </div>
                        <button 
                          onclick="removeFromCart(${item.id})"
                          class="px-3 py-1 rounded text-white transition-all hover:opacity-90"
                          style="background-color: #dc2626; font-size: ${baseSize * 0.85}px;"
                        >
                          Hapus
                        </button>
                      </div>
                    `).join('')}
                  </div>

                  <div class="p-6 rounded-xl shadow-lg" style="background-color: ${config.surface_color};">
                    <h2 style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 20px;">
                      Detail Pengiriman
                    </h2>
                    
                    <form id="checkoutForm" onsubmit="processCheckout(event)">
                      <div class="mb-4">
                        <label for="fullName" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                          Nama Lengkap
                        </label>
                        <input 
                          type="text" 
                          id="fullName" 
                          required
                          value="${user ? user.name : ''}"
                          class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none"
                          style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                        >
                      </div>

                      <div class="mb-4">
                        <label for="phone" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                          Nomor Telepon
                        </label>
                        <input 
                          type="tel" 
                          id="phone" 
                          required
                          value="${user ? user.phone : ''}"
                          class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none"
                          style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                        >
                      </div>

                      <div class="mb-4">
                        <label for="address" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                          Alamat Lengkap
                        </label>
                        <textarea 
                          id="address" 
                          required
                          rows="3"
                          placeholder="Masukkan alamat lengkap untuk pengiriman"
                          class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none"
                          style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                        ></textarea>
                      </div>

                      <div class="mb-4">
                        <label for="paymentMethod" style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; display: block; margin-bottom: 8px; font-weight: 500;">
                          Metode Pembayaran
                        </label>
                        <select 
                          id="paymentMethod" 
                          required
                          class="w-full px-4 py-3 rounded-lg border-2 focus:outline-none"
                          style="border-color: ${config.primary_action_color}; border-opacity: 0.3; font-size: ${baseSize}px; font-family: ${fontStack};"
                        >
                          <option value="">Pilih metode pembayaran</option>
                          <option value="qris">QRIS (Scan & Pay)</option>
                          <option value="cod">Cash on Delivery (COD)</option>
                          <option value="transfer">Transfer Bank</option>
                          <option value="ewallet">E-Wallet</option>
                        </select>
                      </div>
                    </form>
                  </div>
                </div>

                <div>
                  <div class="p-6 rounded-xl shadow-lg sticky top-24" style="background-color: ${config.surface_color};">
                    <h2 style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 20px;">
                      Ringkasan Pesanan
                    </h2>
                    
                    <div class="space-y-3 mb-6">
                      <div class="flex justify-between" style="font-size: ${baseSize}px; color: ${config.text_color};">
                        <span>Subtotal</span>
                        <span>Rp ${subtotal.toLocaleString('id-ID')}</span>
                      </div>
                      <div class="flex justify-between" style="font-size: ${baseSize}px; color: ${config.text_color};">
                        <span>Biaya Pengiriman</span>
                        <span>Rp ${deliveryFee.toLocaleString('id-ID')}</span>
                      </div>
                      <div class="border-t pt-3" style="border-color: ${config.text_color}; border-opacity: 0.2;">
                        <div class="flex justify-between" style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color};">
                          <span>Total</span>
                          <span style="color: ${config.primary_action_color};">Rp ${total.toLocaleString('id-ID')}</span>
                        </div>
                      </div>
                      <div class="mt-4 p-3 rounded-lg" style="background-color: ${config.background_color};">
                        <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color};">
                          ⏱️ <strong>Total Waktu Masak:</strong> ${cart.reduce((sum, item) => Math.max(sum, item.cookTime), 0)} menit
                        </p>
                        <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; margin-top: 8px;">
                          🚚 <strong>Estimasi Pengiriman:</strong> 20-30 menit setelah masak
                        </p>
                      </div>
                    </div>

                    <button 
                      type="submit"
                      form="checkoutForm"
                      class="w-full py-3 rounded-lg font-bold transition-all hover:opacity-90"
                      style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 1.1}px;"
                    >
                      Proses Pembayaran
                    </button>
                  </div>
                </div>
              </div>
            `}
          </main>
        </div>
      `;
    }

    function renderOrderTracking() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      
      if (!orderStatus) return '';

      const stages = [
        { key: 'pending_payment', label: 'Menunggu Pembayaran', icon: '💳', time: null },
        { key: 'confirmed', label: 'Pesanan Dikonfirmasi', icon: '✅', time: orderStatus.confirmedTime },
        { key: 'cooking', label: 'Sedang Dimasak', icon: '👨‍🍳', time: orderStatus.cookingTime },
        { key: 'ready', label: 'Siap Dikirim', icon: '📦', time: orderStatus.readyTime },
        { key: 'delivering', label: 'Dalam Pengiriman', icon: '🚚', time: orderStatus.deliveringTime },
        { key: 'delivered', label: 'Pesanan Tiba', icon: '🎉', time: orderStatus.deliveredTime }
      ];

      const currentStageIndex = stages.findIndex(s => s.key === orderStatus.status);

      return `
        <div class="w-full h-full" style="background-color: ${config.background_color}; font-family: ${fontStack};">
          <header class="shadow-md" style="background-color: ${config.surface_color};">
            <div class="max-w-7xl mx-auto px-6 py-4 flex items-center gap-4">
              <button 
                onclick="backToHome()"
                class="px-4 py-2 rounded-lg transition-all hover:opacity-90"
                style="background-color: ${config.secondary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
              >
                ← Kembali
              </button>
              <h1 style="font-size: ${baseSize * 1.8}px; font-weight: bold; color: ${config.text_color};">
                Tracking Pesanan
              </h1>
            </div>
          </header>

          <main class="max-w-3xl mx-auto px-6 py-8">
            <div class="p-6 rounded-xl shadow-lg mb-6" style="background-color: ${config.surface_color};">
              <div class="text-center mb-6">
                <h2 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 8px;">
                  Order #${orderStatus.orderId}
                </h2>
                <p style="font-size: ${baseSize}px; color: ${config.text_color}; opacity: 0.7;">
                  ${orderStatus.customerName} - ${orderStatus.phone}
                </p>
              </div>

              ${orderStatus.needsQRISPayment && orderStatus.paymentStatus === 'pending' ? `
                <div class="mb-6 p-6 rounded-xl text-center" style="background-color: ${config.background_color}; border: 2px solid ${config.primary_action_color};">
                  <h3 style="font-size: ${baseSize * 1.3}px; font-weight: bold; color: ${config.text_color}; margin-bottom: 16px;">
                    💳 Pembayaran QRIS
                  </h3>
                  <p style="font-size: ${baseSize}px; color: ${config.text_color}; margin-bottom: 20px;">
                    Scan QR Code di bawah untuk membayar
                  </p>
                  
                  <div class="inline-block p-6 rounded-xl" style="background-color: white;">
                    <svg width="200" height="200" viewBox="0 0 200 200">
                      <!-- QR Code Pattern -->
                      <rect width="200" height="200" fill="white"/>
                      
                      <!-- Corner Markers -->
                      <rect x="10" y="10" width="50" height="50" fill="none" stroke="black" stroke-width="8"/>
                      <rect x="20" y="20" width="30" height="30" fill="black"/>
                      
                      <rect x="140" y="10" width="50" height="50" fill="none" stroke="black" stroke-width="8"/>
                      <rect x="150" y="20" width="30" height="30" fill="black"/>
                      
                      <rect x="10" y="140" width="50" height="50" fill="none" stroke="black" stroke-width="8"/>
                      <rect x="20" y="150" width="30" height="30" fill="black"/>
                      
                      <!-- QR Pattern Data -->
                      <rect x="70" y="10" width="8" height="8" fill="black"/>
                      <rect x="70" y="20" width="8" height="8" fill="black"/>
                      <rect x="80" y="10" width="8" height="8" fill="black"/>
                      <rect x="90" y="20" width="8" height="8" fill="black"/>
                      <rect x="100" y="10" width="8" height="8" fill="black"/>
                      <rect x="110" y="20" width="8" height="8" fill="black"/>
                      <rect x="120" y="10" width="8" height="8" fill="black"/>
                      
                      <rect x="10" y="70" width="8" height="8" fill="black"/>
                      <rect x="20" y="70" width="8" height="8" fill="black"/>
                      <rect x="10" y="80" width="8" height="8" fill="black"/>
                      <rect x="30" y="80" width="8" height="8" fill="black"/>
                      <rect x="10" y="90" width="8" height="8" fill="black"/>
                      <rect x="20" y="100" width="8" height="8" fill="black"/>
                      <rect x="10" y="110" width="8" height="8" fill="black"/>
                      <rect x="30" y="110" width="8" height="8" fill="black"/>
                      <rect x="10" y="120" width="8" height="8" fill="black"/>
                      <rect x="20" y="120" width="8" height="8" fill="black"/>
                      
                      <rect x="70" y="70" width="8" height="8" fill="black"/>
                      <rect x="80" y="80" width="8" height="8" fill="black"/>
                      <rect x="90" y="70" width="8" height="8" fill="black"/>
                      <rect x="100" y="80" width="8" height="8" fill="black"/>
                      <rect x="110" y="70" width="8" height="8" fill="black"/>
                      <rect x="120" y="80" width="8" height="8" fill="black"/>
                      <rect x="130" y="70" width="8" height="8" fill="black"/>
                      <rect x="140" y="80" width="8" height="8" fill="black"/>
                      <rect x="150" y="70" width="8" height="8" fill="black"/>
                      <rect x="160" y="80" width="8" height="8" fill="black"/>
                      <rect x="170" y="70" width="8" height="8" fill="black"/>
                      <rect x="180" y="80" width="8" height="8" fill="black"/>
                      
                      <rect x="70" y="90" width="8" height="8" fill="black"/>
                      <rect x="90" y="90" width="8" height="8" fill="black"/>
                      <rect x="110" y="100" width="8" height="8" fill="black"/>
                      <rect x="130" y="90" width="8" height="8" fill="black"/>
                      <rect x="150" y="100" width="8" height="8" fill="black"/>
                      <rect x="170" y="90" width="8" height="8" fill="black"/>
                      <rect x="180" y="100" width="8" height="8" fill="black"/>
                      
                      <rect x="70" y="110" width="8" height="8" fill="black"/>
                      <rect x="80" y="120" width="8" height="8" fill="black"/>
                      <rect x="100" y="110" width="8" height="8" fill="black"/>
                      <rect x="120" y="120" width="8" height="8" fill="black"/>
                      <rect x="140" y="110" width="8" height="8" fill="black"/>
                      <rect x="160" y="120" width="8" height="8" fill="black"/>
                      <rect x="180" y="110" width="8" height="8" fill="black"/>
                      
                      <rect x="70" y="140" width="8" height="8" fill="black"/>
                      <rect x="80" y="150" width="8" height="8" fill="black"/>
                      <rect x="90" y="140" width="8" height="8" fill="black"/>
                      <rect x="100" y="150" width="8" height="8" fill="black"/>
                      <rect x="110" y="140" width="8" height="8" fill="black"/>
                      <rect x="120" y="150" width="8" height="8" fill="black"/>
                      <rect x="130" y="140" width="8" height="8" fill="black"/>
                      <rect x="140" y="150" width="8" height="8" fill="black"/>
                      <rect x="150" y="160" width="8" height="8" fill="black"/>
                      <rect x="160" y="150" width="8" height="8" fill="black"/>
                      <rect x="170" y="160" width="8" height="8" fill="black"/>
                      <rect x="180" y="150" width="8" height="8" fill="black"/>
                      
                      <rect x="70" y="170" width="8" height="8" fill="black"/>
                      <rect x="90" y="170" width="8" height="8" fill="black"/>
                      <rect x="110" y="180" width="8" height="8" fill="black"/>
                      <rect x="130" y="170" width="8" height="8" fill="black"/>
                      <rect x="150" y="180" width="8" height="8" fill="black"/>
                      <rect x="170" y="170" width="8" height="8" fill="black"/>
                      <rect x="180" y="180" width="8" height="8" fill="black"/>
                    </svg>
                  </div>
                  
                  <div class="mt-6">
                    <p style="font-size: ${baseSize * 1.2}px; font-weight: bold; color: ${config.primary_action_color}; margin-bottom: 12px;">
                      Total Pembayaran: Rp ${orderStatus.total.toLocaleString('id-ID')}
                    </p>
                    <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; opacity: 0.7; margin-bottom: 16px;">
                      Gunakan aplikasi mobile banking atau e-wallet Anda
                    </p>
                    <button 
                      onclick="confirmQRISPayment()"
                      class="px-8 py-3 rounded-lg font-bold transition-all hover:opacity-90"
                      style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize}px;"
                    >
                      ✓ Saya Sudah Bayar
                    </button>
                  </div>
                </div>
              ` : ''}

              ${orderStatus.paymentStatus === 'paid' && orderStatus.status !== 'pending_payment' ? `
                <div class="mb-6 p-4 rounded-lg text-center" style="background-color: #D1FAE5; border: 2px solid #10B981;">
                  <p style="font-size: ${baseSize}px; color: #065F46; font-weight: 600;">
                    ✅ Pembayaran Berhasil!
                  </p>
                </div>
              ` : ''}

              <div class="space-y-6 mb-8">
                ${stages.map((stage, idx) => {
                  const isActive = idx === currentStageIndex;
                  const isCompleted = idx < currentStageIndex;
                  const isPending = idx > currentStageIndex;
                  
                  return `
                    <div class="flex items-start gap-4">
                      <div class="flex flex-col items-center">
                        <div class="w-12 h-12 rounded-full flex items-center justify-center ${isActive ? 'pulse' : ''}" 
                             style="background-color: ${isCompleted || isActive ? config.primary_action_color : config.text_color}; 
                                    opacity: ${isPending ? '0.3' : '1'}; 
                                    font-size: ${baseSize * 1.5}px;">
                          ${stage.icon}
                        </div>
                        ${idx < stages.length - 1 ? `
                          <div style="width: 2px; height: 40px; background-color: ${isCompleted ? config.primary_action_color : config.text_color}; opacity: ${isPending ? '0.3' : '1'}; margin-top: 4px;"></div>
                        ` : ''}
                      </div>
                      <div class="flex-1 ${idx < stages.length - 1 ? 'pb-4' : ''}">
                        <h3 style="font-size: ${baseSize * 1.1}px; font-weight: 600; color: ${config.text_color}; opacity: ${isPending ? '0.5' : '1'};">
                          ${stage.label}
                        </h3>
                        ${stage.time ? `
                          <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; opacity: 0.6; margin-top: 4px;">
                            ${stage.time}
                          </p>
                        ` : ''}
                        ${isActive && stage.key === 'cooking' ? `
                          <div class="mt-3 p-3 rounded-lg" style="background-color: ${config.background_color};">
                            <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; font-weight: 600;">
                              ⏱️ Estimasi waktu masak: ${orderStatus.estimatedCookTime} menit
                            </p>
                            <div class="mt-2 h-2 rounded-full" style="background-color: ${config.text_color}; opacity: 0.2; overflow: hidden;">
                              <div class="h-full rounded-full transition-all" style="width: ${orderStatus.cookingProgress}%; background-color: ${config.primary_action_color};"></div>
                            </div>
                          </div>
                        ` : ''}
                        ${isActive && stage.key === 'delivering' ? `
                          <p style="font-size: ${baseSize * 0.9}px; color: ${config.primary_action_color}; font-weight: 600; margin-top: 8px;">
                            Driver: ${orderStatus.driverName} - ${orderStatus.driverPhone}
                          </p>
                          <button 
                            onclick="confirmDeliveryReceived()"
                            class="mt-3 px-6 py-2 rounded-lg font-semibold transition-all hover:opacity-90"
                            style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize * 0.9}px;"
                          >
                            ✓ Barang Sudah Diterima
                          </button>
                        ` : ''}
                        ${stage.key === 'delivered' ? `
                          <div class="mt-3 p-4 rounded-lg" style="background-color: #D1FAE5;">
                            <p style="font-size: ${baseSize * 0.9}px; color: #065F46; font-weight: 600;">
                              🎉 Terima kasih! Pesanan telah selesai.
                            </p>
                          </div>
                        ` : ''}
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>

              <div class="p-4 rounded-lg" style="background-color: ${config.background_color};">
                <h3 style="font-size: ${baseSize * 1.1}px; font-weight: 600; color: ${config.text_color}; margin-bottom: 12px;">
                  Detail Pesanan
                </h3>
                ${orderStatus.items.map(item => `
                  <div class="flex justify-between items-center mb-2">
                    <span style="font-size: ${baseSize * 0.9}px; color: ${config.text_color};">
                      ${item.emoji} ${item.name} x${item.quantity}
                    </span>
                    <span style="font-size: ${baseSize * 0.9}px; color: ${config.text_color}; font-weight: 600;">
                      Rp ${(item.price * item.quantity).toLocaleString('id-ID')}
                    </span>
                  </div>
                `).join('')}
                <div class="border-t mt-3 pt-3" style="border-color: ${config.text_color}; border-opacity: 0.2;">
                  <div class="flex justify-between items-center">
                    <span style="font-size: ${baseSize}px; color: ${config.text_color}; font-weight: bold;">
                      Total
                    </span>
                    <span style="font-size: ${baseSize * 1.2}px; color: ${config.primary_action_color}; font-weight: bold;">
                      Rp ${orderStatus.total.toLocaleString('id-ID')}
                    </span>
                  </div>
                </div>
              </div>

              <div class="mt-4 p-4 rounded-lg" style="background-color: #FEF3C7;">
                <p style="font-size: ${baseSize * 0.9}px; color: ${config.text_color};">
                  📍 <strong>Alamat Pengiriman:</strong><br>
                  ${orderStatus.address}
                </p>
              </div>
            </div>
          </main>
        </div>
      `;
    }

    function renderPrivacyPolicyModal() {
      const fontStack = `${config.font_family}, Arial, sans-serif`;
      const baseSize = config.font_size;
      
      return `
        <div style="position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0,0,0,0.5); z-index: 9999; display: flex; align-items: center; justify-content: center; padding: 20px;" onclick="closePrivacyPolicyModal()">
          <div class="w-full max-w-2xl" style="max-height: 90%; background-color: ${config.surface_color}; border-radius: 16px; overflow: hidden; display: flex; flex-direction: column;" onclick="event.stopPropagation()">
            <div class="flex justify-between items-center px-6 py-4 border-b" style="border-color: ${config.text_color}; border-opacity: 0.1;">
              <h2 style="font-size: ${baseSize * 1.5}px; font-weight: bold; color: ${config.text_color}; font-family: ${fontStack};">
                Privacy Policy & Syarat Ketentuan
              </h2>
              <button 
                onclick="closePrivacyPolicyModal()"
                style="font-size: ${baseSize * 1.5}px; color: ${config.text_color}; background: none; border: none; cursor: pointer;"
              >
                ✕
              </button>
            </div>
            
            <div class="px-6 py-4" style="overflow-y: auto; flex: 1; font-family: ${fontStack};">
              <div style="color: ${config.text_color};">
                <h3 style="font-size: ${baseSize * 1.2}px; font-weight: bold; margin-bottom: 12px; color: ${config.primary_action_color};">
                  📋 Kebijakan Privasi
                </h3>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Kami di <strong>${config.brand_name}</strong> menghargai privasi Anda. Kebijakan privasi ini menjelaskan bagaimana kami mengumpulkan, menggunakan, dan melindungi informasi pribadi Anda.
                </p>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  1. Informasi yang Kami Kumpulkan
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 12px; line-height: 1.6;">
                  Kami mengumpulkan informasi berikut:
                </p>
                <ul style="font-size: ${baseSize * 0.9}px; margin-left: 24px; margin-bottom: 16px; line-height: 1.6;">
                  <li>Nama lengkap</li>
                  <li>Alamat email</li>
                  <li>Nomor telepon</li>
                  <li>Alamat pengiriman</li>
                  <li>Riwayat pesanan dan preferensi</li>
                </ul>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  2. Penggunaan Informasi
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 12px; line-height: 1.6;">
                  Informasi Anda digunakan untuk:
                </p>
                <ul style="font-size: ${baseSize * 0.9}px; margin-left: 24px; margin-bottom: 16px; line-height: 1.6;">
                  <li>Memproses dan mengirimkan pesanan Anda</li>
                  <li>Menghubungi Anda terkait pesanan</li>
                  <li>Meningkatkan layanan kami</li>
                  <li>Mengirim promosi dan penawaran khusus (dengan persetujuan Anda)</li>
                </ul>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  3. Keamanan Data
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Kami menggunakan enkripsi dan langkah keamanan untuk melindungi data pribadi Anda dari akses yang tidak sah.
                </p>

                <h3 style="font-size: ${baseSize * 1.2}px; font-weight: bold; margin-top: 24px; margin-bottom: 12px; color: ${config.primary_action_color};">
                  📜 Syarat & Ketentuan
                </h3>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  1. Pemesanan
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Dengan melakukan pemesanan, Anda setuju untuk memberikan informasi yang akurat dan lengkap. Pesanan hanya akan diproses setelah pembayaran dikonfirmasi.
                </p>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  2. Pembayaran
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Kami menerima berbagai metode pembayaran termasuk QRIS, Transfer Bank, E-Wallet, dan Cash on Delivery (COD). Pembayaran harus dilakukan sesuai dengan metode yang dipilih.
                </p>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  3. Pengiriman
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Estimasi waktu pengiriman adalah 20-30 menit setelah pesanan selesai dimasak. Kami berusaha mengirimkan pesanan tepat waktu, namun keterlambatan dapat terjadi karena kondisi tertentu.
                </p>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  4. Pembatalan & Pengembalian
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  Pembatalan pesanan dapat dilakukan sebelum pesanan mulai dimasak. Pengembalian dana akan diproses dalam 3-5 hari kerja. Produk yang sudah diterima tidak dapat dikembalikan kecuali ada masalah kualitas.
                </p>

                <h4 style="font-size: ${baseSize * 1.05}px; font-weight: 600; margin-top: 20px; margin-bottom: 8px;">
                  5. Tanggung Jawab
                </h4>
                <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 16px; line-height: 1.6;">
                  ${config.brand_name} tidak bertanggung jawab atas alergi makanan atau kondisi kesehatan yang tidak diberitahukan oleh pelanggan sebelum pemesanan.
                </p>

                <div class="mt-6 p-4 rounded-lg" style="background-color: ${config.background_color};">
                  <p style="font-size: ${baseSize * 0.85}px; color: ${config.text_color}; line-height: 1.6;">
                    <strong>Terakhir diperbarui:</strong> ${new Date().toLocaleDateString('id-ID', { year: 'numeric', month: 'long', day: 'numeric' })}<br>
                    Dengan menggunakan layanan kami, Anda menyetujui semua kebijakan di atas.
                  </p>
                </div>
              </div>
            </div>

            <div class="px-6 py-4 border-t" style="border-color: ${config.text_color}; border-opacity: 0.1;">
              <button 
                onclick="closePrivacyPolicyModal()"
                class="w-full py-3 rounded-lg font-semibold transition-all hover:opacity-90"
                style="background-color: ${config.primary_action_color}; color: white; font-size: ${baseSize}px; font-family: ${fontStack};"
              >
                Saya Mengerti
              </button>
            </div>
          </div>
        </div>
      `;
    }

    function render() {
      const app = document.getElementById('app');
      
      if (currentView === 'login') {
        app.innerHTML = renderLoginPage();
      } else if (currentView === 'register') {
        app.innerHTML = renderRegisterPage();
      } else if (currentView === 'home') {
        app.innerHTML = renderHomePage();
      } else if (currentView === 'checkout') {
        app.innerHTML = renderCheckoutPage();
      } else if (currentView === 'tracking') {
        app.innerHTML = renderOrderTracking();
      }
      
      if (showPrivacyPolicy) {
        app.innerHTML += renderPrivacyPolicyModal();
      }
      
      app.classList.add('fade-in');
      
      if (currentView === 'tracking' && orderStatus && orderStatus.status === 'cooking') {
        updateCookingProgress();
      }
    }

    function switchToRegister() {
      currentView = 'register';
      render();
    }

    function switchToLogin() {
      currentView = 'login';
      render();
    }

    function handleLogin(event) {
      event.preventDefault();
      const email = document.getElementById('loginEmail').value;
      const password = document.getElementById('loginPassword').value;
      
      user = {
        name: email.split('@')[0],
        email: email,
        phone: '08123456789'
      };
      
      currentView = 'home';
      render();
    }

    function handleRegister(event) {
      event.preventDefault();
      const name = document.getElementById('registerName').value;
      const email = document.getElementById('registerEmail').value;
      const phone = document.getElementById('registerPhone').value;
      
      user = { name, email, phone };
      
      currentView = 'home';
      render();
    }

    function logout() {
      user = null;
      cart = [];
      orderStatus = null;
      currentView = 'login';
      render();
    }

    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      const existingItem = cart.find(item => item.id === productId);
      
      if (existingItem) {
        existingItem.quantity += 1;
      } else {
        cart.push({ ...product, quantity: 1 });
      }
      
      render();
    }

    function updateQuantity(productId, newQuantity) {
      if (newQuantity <= 0) {
        removeFromCart(productId);
        return;
      }
      
      const item = cart.find(item => item.id === productId);
      if (item) {
        item.quantity = newQuantity;
        render();
      }
    }

    function removeFromCart(productId) {
      cart = cart.filter(item => item.id !== productId);
      render();
    }

    function viewCart() {
      currentView = 'checkout';
      render();
    }

    function backToHome() {
      currentView = 'home';
      render();
    }

    function handleSearch(query) {
      searchQuery = query;
      render();
    }

    function clearSearch() {
      searchQuery = "";
      render();
    }

    function toggleChat() {
      chatOpen = !chatOpen;
      render();
    }

    function sendChatMessage(event) {
      event.preventDefault();
      
      const input = document.getElementById('chatInput');
      const message = input.value.trim();
      
      if (!message) return;
      
      chatMessages.push({ text: message, isUser: true });
      
      const aiResponse = aiChatbot(message);
      chatMessages.push({ text: aiResponse, isUser: false });
      
      input.value = '';
      render();
      
      setTimeout(() => {
        const chatContainer = document.getElementById('chatMessages');
        if (chatContainer) {
          chatContainer.scrollTop = chatContainer.scrollHeight;
        }
      }, 100);
    }

    function processCheckout(event) {
      event.preventDefault();
      
      const fullName = document.getElementById('fullName').value;
      const phone = document.getElementById('phone').value;
      const address = document.getElementById('address').value;
      const paymentMethod = document.getElementById('paymentMethod').value;
      
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      const total = subtotal + 10000;
      const maxCookTime = cart.reduce((max, item) => Math.max(max, item.cookTime), 0);
      
      orderStatus = {
        orderId: 'PLZ' + Math.random().toString(36).substr(2, 9).toUpperCase(),
        customerName: fullName,
        phone: phone,
        address: address,
        paymentMethod: paymentMethod,
        items: [...cart],
        total: total,
        status: paymentMethod === 'qris' ? 'pending_payment' : 'confirmed',
        confirmedTime: paymentMethod === 'qris' ? null : new Date().toLocaleTimeString('id-ID'),
        estimatedCookTime: maxCookTime,
        cookingProgress: 0,
        driverName: 'Ahmad Rizki',
        driverPhone: '0812-3456-7890',
        paymentStatus: paymentMethod === 'qris' ? 'pending' : 'paid',
        needsQRISPayment: paymentMethod === 'qris'
      };
      
      cart = [];
      
      if (paymentMethod !== 'qris') {
        setTimeout(() => {
          orderStatus.status = 'cooking';
          orderStatus.cookingTime = new Date().toLocaleTimeString('id-ID');
          render();
        }, 2000);
      }
      
      currentView = 'tracking';
      render();
    }

    function updateCookingProgress() {
      if (!orderStatus || orderStatus.status !== 'cooking') return;
      
      const interval = setInterval(() => {
        if (orderStatus.cookingProgress >= 100) {
          clearInterval(interval);
          orderStatus.status = 'ready';
          orderStatus.readyTime = new Date().toLocaleTimeString('id-ID');
          
          setTimeout(() => {
            orderStatus.status = 'delivering';
            orderStatus.deliveringTime = new Date().toLocaleTimeString('id-ID');
            render();
          }, 3000);
          
          render();
          return;
        }
        
        orderStatus.cookingProgress += 10;
        render();
      }, (orderStatus.estimatedCookTime * 1000 * 60) / 10);
    }

    function viewOrderTracking() {
      currentView = 'tracking';
      render();
    }

    function confirmQRISPayment() {
      if (!orderStatus) return;
      
      orderStatus.paymentStatus = 'paid';
      orderStatus.status = 'confirmed';
      orderStatus.confirmedTime = new Date().toLocaleTimeString('id-ID');
      orderStatus.needsQRISPayment = false;
      
      render();
      
      setTimeout(() => {
        orderStatus.status = 'cooking';
        orderStatus.cookingTime = new Date().toLocaleTimeString('id-ID');
        render();
      }, 2000);
    }

    function confirmDeliveryReceived() {
      if (!orderStatus) return;
      
      orderStatus.status = 'delivered';
      orderStatus.deliveredTime = new Date().toLocaleTimeString('id-ID');
      render();
    }

    function showPrivacyPolicyModal() {
      showPrivacyPolicy = true;
      render();
    }

    function closePrivacyPolicyModal() {
      showPrivacyPolicy = false;
      render();
    }

    async function onConfigChange(newConfig) {
      config = { ...config, ...newConfig };
      render();
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities: (config) => ({
          recolorables: [
            {
              get: () => config.background_color || defaultConfig.background_color,
              set: (value) => {
                config.background_color = value;
                window.elementSdk.setConfig({ background_color: value });
              }
            },
            {
              get: () => config.surface_color || defaultConfig.surface_color,
              set: (value) => {
                config.surface_color = value;
                window.elementSdk.setConfig({ surface_color: value });
              }
            },
            {
              get: () => config.text_color || defaultConfig.text_color,
              set: (value) => {
                config.text_color = value;
                window.elementSdk.setConfig({ text_color: value });
              }
            },
            {
              get: () => config.primary_action_color || defaultConfig.primary_action_color,
              set: (value) => {
                config.primary_action_color = value;
                window.elementSdk.setConfig({ primary_action_color: value });
              }
            },
            {
              get: () => config.secondary_action_color || defaultConfig.secondary_action_color,
              set: (value) => {
                config.secondary_action_color = value;
                window.elementSdk.setConfig({ secondary_action_color: value });
              }
            }
          ],
          borderables: [],
          fontEditable: {
            get: () => config.font_family || defaultConfig.font_family,
            set: (value) => {
              config.font_family = value;
              window.elementSdk.setConfig({ font_family: value });
            }
          },
          fontSizeable: {
            get: () => config.font_size || defaultConfig.font_size,
            set: (value) => {
              config.font_size = value;
              window.elementSdk.setConfig({ font_size: value });
            }
          }
        }),
        mapToEditPanelValues: (config) => new Map([
          ["brand_name", config.brand_name || defaultConfig.brand_name],
          ["tagline", config.tagline || defaultConfig.tagline],
          ["welcome_message", config.welcome_message || defaultConfig.welcome_message],
          ["checkout_title", config.checkout_title || defaultConfig.checkout_title]
        ])
      });
    }

    render();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9b2e466ac1808a13',t:'MTc2NjU2MDE4Ni4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
