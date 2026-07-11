# ez-cart
SMART SHOPPING TANPA KASIR DENGAN  TEKNOLOGI AI DAN RFID
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EZ-CART | Smart Shopping AI & RFID</title>
    
    <!-- Google Fonts: Poppins -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS (CDN for standalone file) -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- SweetAlert2 -->
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        dark: '#0F172A',
                        emerald: {
                            400: '#34D399',
                            500: '#10B981',
                            600: '#059669',
                        }
                    },
                    fontFamily: {
                        sans: ['Poppins', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0F172A;
            color: #F8FAFC;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* Glassmorphism Classes */
        .glass {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
        }
        
        .glass-card {
            background: linear-gradient(145deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.01) 100%);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 1.5rem;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .glass-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 40px -10px rgba(16, 185, 129, 0.3);
            border-color: rgba(16, 185, 129, 0.3);
        }

        .glass-nav {
            background: rgba(15, 23, 42, 0.7);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* Gradients & Text */
        .text-gradient {
            background: linear-gradient(135deg, #10B981 0%, #34D399 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Custom Inputs */
        .glass-input {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: white;
            transition: all 0.3s;
        }
        .glass-input:focus {
            outline: none;
            border-color: #10B981;
            background: rgba(255, 255, 255, 0.08);
            box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.1);
        }

        /* Buttons */
        .btn-primary {
            background: linear-gradient(135deg, #10B981 0%, #059669 100%);
            color: white;
            transition: all 0.3s ease;
        }
        .btn-primary:hover {
            box-shadow: 0 8px 25px -5px rgba(16, 185, 129, 0.5);
            transform: translateY(-2px);
        }

        /* SPA View Transitions */
        .view-section {
            display: none;
            opacity: 0;
            animation: fadeIn 0.4s ease forwards;
        }
        .view-section.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Loading Screen */
        #loader {
            position: fixed;
            inset: 0;
            background: #0F172A;
            z-index: 9999;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: opacity 0.5s ease;
        }
        .spinner {
            width: 50px;
            height: 50px;
            border: 3px solid rgba(16, 185, 129, 0.3);
            border-radius: 50%;
            border-top-color: #10B981;
            animation: spin 1s ease-in-out infinite;
        }
        @keyframes spin { to { transform: rotate(360deg); } }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #0F172A; }
        ::-webkit-scrollbar-thumb { background: #10B981; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #059669; }
        
        /* Floating RFID Simulator Button */
        .rfid-fab {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 50;
            animation: pulse-emerald 2s infinite;
        }
        @keyframes pulse-emerald {
            0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7); }
            70% { box-shadow: 0 0 0 20px rgba(16, 185, 129, 0); }
            100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
        }
    </style>
</head>
<body class="antialiased min-h-screen flex flex-col">

    <!-- Global Loader -->
    <div id="loader">
        <div class="flex flex-col items-center">
            <div class="spinner mb-4"></div>
            <h2 class="text-xl font-semibold text-emerald-400 tracking-wider">EZ-CART AI</h2>
            <p class="text-gray-400 text-sm mt-2">Inisialisasi Sistem...</p>
        </div>
    </div>

    <!-- Navigation Bar -->
    <nav class="glass-nav fixed w-full top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <div class="flex items-center cursor-pointer" onclick="app.navigate('landing')">
                    <i class="fas fa-shopping-cart text-3xl text-emerald-500 mr-3"></i>
                    <span class="font-bold text-2xl tracking-tight text-white">EZ-<span class="text-emerald-500">CART</span></span>
                </div>
                
                <!-- Desktop Menu -->
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-8" id="nav-menu">
                        <!-- Populated by JS based on Auth state -->
                    </div>
                </div>

                <!-- Mobile menu button -->
                <div class="md:hidden flex items-center">
                    <button onclick="document.getElementById('mobile-menu').classList.toggle('hidden')" class="text-gray-300 hover:text-white focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden glass border-t border-gray-700">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3" id="mobile-nav-menu">
                 <!-- Populated by JS -->
            </div>
        </div>
    </nav>

    <!-- Main Content Area -->
    <main class="flex-grow pt-20" id="main-content">
        
        <!-- ========================================== -->
        <!-- VIEW: LANDING PAGE -->
        <!-- ========================================== -->
        <section id="view-landing" class="view-section active h-[calc(100vh-80px)] flex items-center relative overflow-hidden">
            <!-- Background Decorations -->
            <div class="absolute top-0 left-1/4 w-96 h-96 bg-emerald-500/20 rounded-full blur-[100px] pointer-events-none"></div>
            <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-blue-500/20 rounded-full blur-[100px] pointer-events-none"></div>
            
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full">
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                    <div>
                        <div class="inline-flex items-center px-4 py-2 rounded-full glass mb-6 text-sm text-emerald-400 font-medium">
                            <i class="fas fa-microchip mr-2"></i> Sistem AI & RFID Generasi Baru
                        </div>
                        <h1 class="text-5xl md:text-7xl font-bold leading-tight mb-6">
                            Smart Shopping<br>
                            <span class="text-gradient">Tanpa Kasir</span>
                        </h1>
                        <p class="text-lg text-gray-400 mb-8 max-w-lg">
                            Rasakan pengalaman berbelanja masa depan. Ambil barang Anda, teknologi RFID otomatis mencatatnya, dan AI merekomendasikan kebutuhan Anda. Tanpa antre.
                        </p>
                        <div class="flex flex-col sm:flex-row gap-4">
                            <button onclick="app.navigate('login')" class="btn-primary px-8 py-4 rounded-xl font-semibold flex items-center justify-center">
                                Mulai Belanja <i class="fas fa-arrow-right ml-2"></i>
                            </button>
                            <button onclick="app.navigate('about')" class="glass px-8 py-4 rounded-xl font-semibold hover:bg-white/10 transition flex items-center justify-center">
                                Pelajari Sistem <i class="fas fa-info-circle ml-2"></i>
                            </button>
                        </div>
                    </div>
                    <div class="hidden lg:block relative">
                        <!-- Mockup Illustration -->
                        <div class="glass-card p-6 relative z-10 aspect-square flex flex-col items-center justify-center border-emerald-500/30">
                            <i class="fas fa-robot text-9xl text-emerald-500 mb-8 opacity-80"></i>
                            <div class="absolute w-full h-full border border-emerald-500/50 rounded-2xl animate-ping opacity-20"></div>
                            <h3 class="text-2xl font-bold mb-2">Auto-Detection</h3>
                            <p class="text-gray-400 text-center">RFID Sensor memindai seluruh item dalam keranjang secara instan.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: LOGIN -->
        <!-- ========================================== -->
        <section id="view-login" class="view-section py-20 relative">
            <div class="max-w-md mx-auto px-4 relative z-10">
                <div class="glass-card p-8 sm:p-10">
                    <div class="text-center mb-8">
                        <i class="fas fa-user-circle text-5xl text-emerald-500 mb-4"></i>
                        <h2 class="text-3xl font-bold">Selamat Datang</h2>
                        <p class="text-gray-400 mt-2">Login ke akun EZ-CART Anda</p>
                    </div>
                    <form id="loginForm" onsubmit="app.handleLogin(event)">
                        <div class="mb-5">
                            <label class="block text-sm font-medium text-gray-300 mb-2">Email</label>
                            <div class="relative">
                                <i class="fas fa-envelope absolute left-4 top-3.5 text-gray-400"></i>
                                <input type="email" id="loginEmail" required class="glass-input w-full pl-11 pr-4 py-3 rounded-xl" placeholder="nama@email.com">
                            </div>
                        </div>
                        <div class="mb-6">
                            <label class="block text-sm font-medium text-gray-300 mb-2">Password</label>
                            <div class="relative">
                                <i class="fas fa-lock absolute left-4 top-3.5 text-gray-400"></i>
                                <input type="password" id="loginPassword" required class="glass-input w-full pl-11 pr-4 py-3 rounded-xl" placeholder="••••••••">
                            </div>
                        </div>
                        <div class="flex items-center justify-between mb-6">
                            <label class="flex items-center text-sm text-gray-400 cursor-pointer">
                                <input type="checkbox" class="mr-2 rounded border-gray-600 bg-gray-800 text-emerald-500 focus:ring-emerald-500"> Remember me
                            </label>
                            <a href="#" class="text-sm text-emerald-400 hover:text-emerald-300">Lupa Password?</a>
                        </div>
                        <button type="submit" class="btn-primary w-full py-3 rounded-xl font-semibold mb-4">Login Sekarang</button>
                        
                        <div class="relative flex items-center justify-center mb-4">
                            <span class="absolute bg-slate-900 px-3 text-sm text-gray-500">ATAU</span>
                            <div class="w-full h-px bg-gray-700"></div>
                        </div>
                        
                        <button type="button" class="glass w-full py-3 rounded-xl font-medium flex items-center justify-center hover:bg-white/5 transition">
                            <i class="fab fa-google mr-2 text-red-500"></i> Login dengan Google
                        </button>
                    </form>
                    <p class="mt-8 text-center text-gray-400 text-sm">
                        Belum punya akun? <a href="#" onclick="app.navigate('register')" class="text-emerald-400 font-semibold hover:underline">Daftar disini</a>
                    </p>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: REGISTER -->
        <!-- ========================================== -->
        <section id="view-register" class="view-section py-10 relative">
            <div class="max-w-lg mx-auto px-4 relative z-10">
                <div class="glass-card p-8">
                    <div class="text-center mb-8">
                        <h2 class="text-3xl font-bold">Buat Akun Baru</h2>
                        <p class="text-gray-400 mt-2">Mulai pengalaman smart shopping</p>
                    </div>
                    <form id="registerForm" onsubmit="app.handleRegister(event)">
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-300 mb-1">Nama Lengkap</label>
                            <input type="text" required class="glass-input w-full px-4 py-3 rounded-xl" placeholder="Budi Santoso">
                        </div>
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-300 mb-1">Email</label>
                            <input type="email" required class="glass-input w-full px-4 py-3 rounded-xl" placeholder="budi@email.com">
                        </div>
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-300 mb-1">Nomor HP</label>
                            <input type="tel" required class="glass-input w-full px-4 py-3 rounded-xl" placeholder="08123456789">
                        </div>
                        <div class="grid grid-cols-2 gap-4 mb-6">
                            <div>
                                <label class="block text-sm font-medium text-gray-300 mb-1">Password</label>
                                <input type="password" required class="glass-input w-full px-4 py-3 rounded-xl" placeholder="••••••••">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-gray-300 mb-1">Konfirmasi</label>
                                <input type="password" required class="glass-input w-full px-4 py-3 rounded-xl" placeholder="••••••••">
                            </div>
                        </div>
                        <button type="submit" class="btn-primary w-full py-3 rounded-xl font-semibold mb-4">Daftar Akun</button>
                    </form>
                    <p class="text-center text-gray-400 text-sm">
                        Sudah punya akun? <a href="#" onclick="app.navigate('login')" class="text-emerald-400 font-semibold hover:underline">Login disini</a>
                    </p>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: USER DASHBOARD -->
        <!-- ========================================== -->
        <section id="view-dashboard-user" class="view-section py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- User Header Info -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                    <!-- Profile Card -->
                    <div class="glass-card p-6 flex items-center md:col-span-2 relative overflow-hidden">
                        <div class="absolute top-0 right-0 p-4 opacity-10">
                            <i class="fas fa-id-card text-9xl"></i>
                        </div>
                        <img src="https://ui-avatars.com/api/?name=User&background=10B981&color=fff" id="userAvatar" class="w-20 h-20 rounded-full border-2 border-emerald-500 mr-6 shadow-lg z-10" alt="Profile">
                        <div class="z-10">
                            <h2 class="text-2xl font-bold" id="dashboardUserName">Memuat...</h2>
                            <p class="text-emerald-400 text-sm mb-1"><i class="fas fa-star mr-1"></i> Member Premium</p>
                            <p class="text-gray-400 text-sm">Bergabung sejak: 2026</p>
                        </div>
                    </div>
                    <!-- Balance Card -->
                    <div class="glass-card p-6 flex flex-col justify-center relative overflow-hidden bg-gradient-to-br from-slate-800 to-emerald-900/20">
                        <p class="text-gray-300 mb-1">Saldo E-Wallet</p>
                        <h3 class="text-3xl font-bold text-white mb-2" id="dashboardUserSaldo">Rp 0</h3>
                        <div class="flex gap-2">
                            <button class="bg-emerald-500/20 hover:bg-emerald-500/40 text-emerald-400 px-3 py-1 rounded text-sm transition"><i class="fas fa-plus mr-1"></i> Topup</button>
                            <button onclick="app.navigate('history')" class="bg-white/5 hover:bg-white/10 text-white px-3 py-1 rounded text-sm transition"><i class="fas fa-history mr-1"></i> Riwayat</button>
                        </div>
                    </div>
                </div>

                <!-- AI Recommendation Section -->
                <div class="mb-10">
                    <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between mb-6 gap-4">
                        <div>
                            <h3 class="text-xl font-bold flex items-center">
                                <i class="fas fa-brain text-emerald-500 mr-2"></i> Rekomendasi AI Untuk Anda
                            </h3>
                            <span class="text-sm text-gray-400">Berdasarkan riwayat & favorit</span>
                        </div>
                        <button onclick="app.askAIAssistant()" class="glass px-4 py-2 rounded-lg text-sm text-emerald-400 hover:bg-emerald-900/30 transition flex items-center border-emerald-500/30 font-semibold shadow-[0_0_15px_rgba(16,185,129,0.2)]">
                            ✨ Tanya Asisten AI
                        </button>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6" id="aiRecommendationsGrid">
                        <!-- Populated by JS -->
                    </div>
                </div>

                <!-- QR Member -->
                <div class="glass-card p-8 text-center max-w-sm mx-auto">
                    <h3 class="text-xl font-bold mb-4">QR Member / Akses Gate</h3>
                    <div class="bg-white p-4 rounded-xl inline-block mb-4 shadow-lg shadow-emerald-500/20">
                        <!-- Fake QR code generated via API -->
                        <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=EZCART-USER-ID" id="memberQrImg" alt="QR Code">
                    </div>
                    <p class="text-sm text-gray-400">Scan QR ini di pintu masuk/keluar untuk memverifikasi identitas Anda.</p>
                </div>
            </div>

            <!-- Floating RFID Scan Button (Simulation) -->
            <button onclick="app.simulateRFIDScan()" class="rfid-fab btn-primary w-16 h-16 rounded-full flex items-center justify-center text-2xl shadow-lg" title="Simulasi Scan RFID">
                <i class="fas fa-wifi"></i>
            </button>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: CART -->
        <!-- ========================================== -->
        <section id="view-cart" class="view-section py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center mb-8 border-b border-gray-700 pb-4">
                    <h2 class="text-3xl font-bold">
                        <i class="fas fa-shopping-basket text-emerald-500 mr-3"></i>Keranjang Belanja
                    </h2>
                    <button onclick="app.generateRecipe()" class="btn-primary px-4 py-2 rounded-lg text-sm font-bold shadow-lg flex items-center shadow-emerald-500/20">
                        ✨ Ide Resep AI
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Cart Items -->
                    <div class="lg:col-span-2 space-y-4" id="cartItemsContainer">
                        <!-- Empty State -->
                        <div class="glass-card p-12 text-center text-gray-400">
                            <i class="fas fa-box-open text-6xl mb-4 opacity-50"></i>
                            <p>Keranjang kosong. Mulai scan RFID produk.</p>
                        </div>
                    </div>

                    <!-- Checkout Summary -->
                    <div class="glass-card p-6 h-fit sticky top-28">
                        <h3 class="text-xl font-bold mb-4">Ringkasan Belanja</h3>
                        <div class="space-y-3 text-gray-300 border-b border-gray-700 pb-4 mb-4">
                            <div class="flex justify-between">
                                <span>Total Harga (<span id="cartTotalItems">0</span> barang)</span>
                                <span id="cartSubtotal">Rp 0</span>
                            </div>
                            <div class="flex justify-between text-emerald-400">
                                <span>Diskon AI Member</span>
                                <span id="cartDiscount">- Rp 0</span>
                            </div>
                            <div class="flex justify-between">
                                <span>PPN (11%)</span>
                                <span id="cartTax">Rp 0</span>
                            </div>
                        </div>
                        <div class="flex justify-between items-center mb-6">
                            <span class="text-lg font-bold">Grand Total</span>
                            <span class="text-2xl font-bold text-emerald-400" id="cartGrandTotal">Rp 0</span>
                        </div>
                        <button onclick="app.navigate('payment')" class="btn-primary w-full py-3 rounded-xl font-bold text-lg shadow-lg flex items-center justify-center" id="btnCheckout" disabled>
                            Lanjut Pembayaran <i class="fas fa-check-circle ml-2"></i>
                        </button>
                    </div>
                </div>
            </div>
            
            <button onclick="app.simulateRFIDScan()" class="rfid-fab btn-primary w-16 h-16 rounded-full flex items-center justify-center text-2xl shadow-lg" title="Simulasi Scan RFID">
                <i class="fas fa-wifi"></i>
            </button>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: PAYMENT -->
        <!-- ========================================== -->
        <section id="view-payment" class="view-section py-10">
            <div class="max-w-3xl mx-auto px-4">
                <div class="glass-card p-8">
                    <div class="flex items-center mb-8 border-b border-gray-700 pb-4">
                        <button onclick="app.navigate('cart')" class="text-gray-400 hover:text-white mr-4"><i class="fas fa-arrow-left text-xl"></i></button>
                        <h2 class="text-2xl font-bold">Pilih Metode Pembayaran</h2>
                    </div>

                    <div class="mb-8 p-4 bg-emerald-900/20 rounded-xl border border-emerald-500/30 flex justify-between items-center">
                        <span class="text-gray-300">Total Tagihan</span>
                        <span class="text-3xl font-bold text-white" id="paymentTotalAmount">Rp 0</span>
                    </div>

                    <div class="space-y-4 mb-8">
                        <!-- QRIS -->
                        <label class="glass p-4 rounded-xl flex items-center cursor-pointer hover:bg-white/5 transition border border-transparent has-[:checked]:border-emerald-500 has-[:checked]:bg-emerald-900/10">
                            <input type="radio" name="payment_method" value="QRIS" class="hidden" checked>
                            <div class="w-12 h-12 bg-white rounded flex items-center justify-center mr-4">
                                <i class="fas fa-qrcode text-blue-800 text-2xl"></i>
                            </div>
                            <div class="flex-grow">
                                <h4 class="font-bold text-lg">QRIS</h4>
                                <p class="text-sm text-gray-400">Scan dengan e-wallet / m-banking</p>
                            </div>
                            <div class="w-6 h-6 rounded-full border-2 border-emerald-500 flex items-center justify-center bg-emerald-500 text-white opacity-0 transition-opacity payment-check">
                                <i class="fas fa-check text-xs"></i>
                            </div>
                        </label>
                        
                        <!-- Saldo / E-Wallet -->
                        <label class="glass p-4 rounded-xl flex items-center cursor-pointer hover:bg-white/5 transition border border-transparent has-[:checked]:border-emerald-500 has-[:checked]:bg-emerald-900/10">
                            <input type="radio" name="payment_method" value="Saldo EZ-CART" class="hidden">
                            <div class="w-12 h-12 bg-emerald-500/20 rounded flex items-center justify-center mr-4 text-emerald-500">
                                <i class="fas fa-wallet text-2xl"></i>
                            </div>
                            <div class="flex-grow">
                                <h4 class="font-bold text-lg">Saldo EZ-CART</h4>
                                <p class="text-sm text-gray-400">Sisa saldo: Rp 500.000</p>
                            </div>
                            <div class="w-6 h-6 rounded-full border-2 border-emerald-500 flex items-center justify-center bg-emerald-500 text-white opacity-0 transition-opacity payment-check">
                                <i class="fas fa-check text-xs"></i>
                            </div>
                        </label>
                    </div>

                    <button onclick="app.processPayment()" class="btn-primary w-full py-4 rounded-xl font-bold text-xl shadow-lg shadow-emerald-500/30">
                        Bayar Sekarang
                    </button>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: TRANSACTION HISTORY -->
        <!-- ========================================== -->
        <section id="view-history" class="view-section py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4">
                    <h2 class="text-3xl font-bold"><i class="fas fa-history text-emerald-500 mr-3"></i>Riwayat Transaksi</h2>
                    <div class="flex gap-2">
                        <button class="glass px-4 py-2 rounded-lg text-sm hover:bg-white/10"><i class="fas fa-file-pdf text-red-400 mr-2"></i>Export PDF</button>
                        <button class="glass px-4 py-2 rounded-lg text-sm hover:bg-white/10"><i class="fas fa-print text-blue-400 mr-2"></i>Print</button>
                    </div>
                </div>

                <div class="glass-card overflow-hidden">
                    <div class="p-4 border-b border-gray-700 flex gap-4">
                        <div class="relative flex-grow">
                            <i class="fas fa-search absolute left-3 top-3 text-gray-400"></i>
                            <input type="text" placeholder="Cari transaksi..." class="glass-input w-full pl-10 pr-4 py-2 rounded-lg text-sm">
                        </div>
                        <select class="glass-input px-4 py-2 rounded-lg text-sm bg-[#1e293b]">
                            <option>Semua Waktu</option>
                            <option>Bulan Ini</option>
                            <option>Bulan Lalu</option>
                        </select>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-white/5 text-gray-400 text-sm border-b border-gray-700">
                                    <th class="p-4 font-semibold">ID Transaksi</th>
                                    <th class="p-4 font-semibold">Tanggal</th>
                                    <th class="p-4 font-semibold">Item</th>
                                    <th class="p-4 font-semibold">Total</th>
                                    <th class="p-4 font-semibold">Metode</th>
                                    <th class="p-4 font-semibold">Status</th>
                                    <th class="p-4 font-semibold text-center">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="historyTableBody" class="divide-y divide-gray-700/50">
                                <!-- Populated by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- VIEW: ADMIN DASHBOARD -->
        <!-- ========================================== -->
        <section id="view-dashboard-admin" class="view-section py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-bold mb-8">Admin Dashboard <span class="text-emerald-500 text-lg">v1.0</span></h2>
                
                <!-- Stats Grid -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                    <div class="glass-card p-6 border-l-4 border-l-blue-500">
                        <p class="text-gray-400 text-sm mb-1">Pendapatan Hari Ini</p>
                        <h3 class="text-2xl font-bold text-white">Rp 12.450.000</h3>
                        <p class="text-emerald-400 text-xs mt-2"><i class="fas fa-arrow-up"></i> 14% dari kemarin</p>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-l-emerald-500">
                        <p class="text-gray-400 text-sm mb-1">Total Transaksi</p>
                        <h3 class="text-2xl font-bold text-white">156</h3>
                        <p class="text-emerald-400 text-xs mt-2"><i class="fas fa-arrow-up"></i> 5% dari kemarin</p>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-l-purple-500">
                        <p class="text-gray-400 text-sm mb-1">User Aktif</p>
                        <h3 class="text-2xl font-bold text-white">2,845</h3>
                        <p class="text-emerald-400 text-xs mt-2"><i class="fas fa-arrow-up"></i> +12 user baru</p>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-l-amber-500">
                        <p class="text-gray-400 text-sm mb-1">RFID Scans (Realtime)</p>
                        <h3 class="text-2xl font-bold text-white" id="adminRfidCounter">842</h3>
                        <p class="text-gray-400 text-xs mt-2 animate-pulse text-amber-400">● Live monitoring</p>
                    </div>
                </div>

                <!-- Charts -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-8">
                    <div class="glass-card p-6 lg:col-span-2">
                        <h3 class="text-lg font-bold mb-4">Statistik Penjualan</h3>
                        <canvas id="salesChart" height="100"></canvas>
                    </div>
                    <div class="glass-card p-6">
                        <h3 class="text-lg font-bold mb-4">Kategori Terlaris</h3>
                        <canvas id="categoryChart" height="200"></canvas>
                    </div>
                </div>

                <!-- Management Table -->
                <div class="glass-card p-6">
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="text-lg font-bold">Manajemen Produk (Sync Google Sheet)</h3>
                        <!-- Tombol Tambah Produk diperbarui dengan event onclick -->
                        <button onclick="app.tambahProduk()" class="btn-primary px-4 py-2 rounded text-sm"><i class="fas fa-plus mr-1"></i> Tambah Produk</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-sm">
                            <thead>
                                <tr class="text-gray-400 border-b border-gray-700">
                                    <th class="pb-3">Kode RFID</th>
                                    <th class="pb-3">Nama Produk</th>
                                    <th class="pb-3">Kategori</th>
                                    <th class="pb-3">Harga</th>
                                    <th class="pb-3">Stok</th>
                                    <th class="pb-3 text-right">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="adminProductsTable" class="divide-y divide-gray-700/50">
                                <!-- Populated by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="glass border-t border-gray-800 mt-auto">
        <div class="max-w-7xl mx-auto px-4 py-8">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-4 md:mb-0">
                    <span class="font-bold text-xl text-white">EZ-<span class="text-emerald-500">CART</span></span>
                    <p class="text-gray-400 text-sm mt-1">Smart Shopping AI & RFID System</p>
                </div>
                <div class="flex space-x-6 text-sm text-gray-400">
                    <a href="#" class="hover:text-emerald-400">Bantuan</a>
                    <a href="#" class="hover:text-emerald-400">Privasi</a>
                    <a href="#" class="hover:text-emerald-400">Syarat & Ketentuan</a>
                </div>
            </div>
            <div class="mt-4 text-center text-gray-500 text-xs">
                &copy; 2026 EZ-CART Technology. All rights reserved. (Prototype)
            </div>
        </div>
    </footer>

    <!-- CSS Fix for Payment Radio Buttons -->
    <style>
        input[type="radio"]:checked ~ .payment-check { opacity: 1; }
    </style>

    <!-- Application Logic -->
    <script>
        const apiKey = ""; // API Key disediakan secara otomatis oleh environment saat runtime

        // --- 1. MOCK DATA & STATE MANAGEMENT ---
        // Karena kita tidak bisa hit langsung Google Apps Script live dalam environment ini, 
        // kita membuat arsitektur simulasi API yang mengembalikan response seperti dari Code.gs

        const MockDB = {
            products: [
                { id: 'P001', rfid: 'RF-1001', nama: 'Apple MacBook Pro M3', kategori: 'Elektronik', harga: 25000000, stok: 10, img: 'fa-laptop' },
                { id: 'P002', rfid: 'RF-1002', nama: 'AirPods Pro Gen 2', kategori: 'Elektronik', harga: 4500000, stok: 25, img: 'fa-headphones' },
                { id: 'P003', rfid: 'RF-1003', nama: 'Kopi Arabica Premium 200g', kategori: 'Makanan & Minuman', harga: 85000, stok: 100, img: 'fa-coffee' },
                { id: 'P004', rfid: 'RF-1004', nama: 'Tesla Tumbler Smart', kategori: 'Aksesoris', harga: 450000, stok: 50, img: 'fa-mug-hot' },
                { id: 'P005', rfid: 'RF-1005', nama: 'Oat Milk Barista Edition', kategori: 'Makanan & Minuman', harga: 65000, stok: 80, img: 'fa-glass-water' },
                { id: 'P006', rfid: 'RF-1006', nama: 'Keyboard Mechanical Keychron', kategori: 'Elektronik', harga: 1500000, stok: 15, img: 'fa-keyboard' },
            ],
            transactions: []
        };

        const app = {
            state: {
                currentView: 'landing',
                user: null, // null = guest, object = logged in
                cart: []
            },

            // --- 2. ROUTER & NAVIGATION ---
            navigate(viewId) {
                // Hide all views
                document.querySelectorAll('.view-section').forEach(el => {
                    el.classList.remove('active');
                });
                
                // Show target view
                const target = document.getElementById(`view-${viewId}`);
                if (target) {
                    target.classList.add('active');
                    this.state.currentView = viewId;
                    window.scrollTo(0,0);
                    
                    // Specific View Initializers
                    if (viewId === 'dashboard-user') this.renderUserDashboard();
                    if (viewId === 'dashboard-admin') this.renderAdminDashboard();
                    if (viewId === 'cart') this.renderCart();
                    if (viewId === 'history') this.renderHistory();
                    
                    this.updateNavbar();
                }
            },

            updateNavbar() {
                const nav = document.getElementById('nav-menu');
                const mNav = document.getElementById('mobile-nav-menu');
                
                let html = '';
                if (!this.state.user) {
                    html = `
                        <a href="#" onclick="app.navigate('landing')" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Beranda</a>
                        <a href="#" onclick="app.navigate('login')" class="text-emerald-400 font-bold px-3 py-2 rounded-md text-sm hover:text-emerald-300">Login</a>
                    `;
                } else if (this.state.user.role === 'Admin') {
                    html = `
                        <a href="#" onclick="app.navigate('dashboard-admin')" class="text-emerald-400 font-bold px-3 py-2 rounded-md text-sm">Dashboard Admin</a>
                        <a href="#" onclick="app.logout()" class="text-red-400 hover:text-red-300 px-3 py-2 rounded-md text-sm font-medium">Logout</a>
                    `;
                } else {
                    const cartCount = this.state.cart.reduce((sum, item) => sum + item.qty, 0);
                    html = `
                        <a href="#" onclick="app.navigate('dashboard-user')" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Dashboard</a>
                        <a href="#" onclick="app.navigate('history')" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Riwayat</a>
                        <a href="#" onclick="app.navigate('cart')" class="text-emerald-400 font-bold px-3 py-2 rounded-md text-sm relative">
                            <i class="fas fa-shopping-cart"></i> Cart 
                            ${cartCount > 0 ? `<span class="absolute top-0 right-0 -mt-1 -mr-2 bg-red-500 text-white text-[10px] w-4 h-4 flex items-center justify-center rounded-full">${cartCount}</span>` : ''}
                        </a>
                        <a href="#" onclick="app.logout()" class="text-gray-400 hover:text-red-400 px-3 py-2 rounded-md text-sm font-medium ml-4"><i class="fas fa-sign-out-alt"></i></a>
                    `;
                }
                
                nav.innerHTML = html;
                mNav.innerHTML = html.replace(/px-3 py-2/g, 'block px-3 py-4 border-b border-gray-700');
            },

            // --- 3. AUTHENTICATION (Simulated GAS) ---
            handleLogin(e) {
                e.preventDefault();
                const email = document.getElementById('loginEmail').value;
                this.showLoader(true);
                
                setTimeout(() => {
                    this.showLoader(false);
                    // Mock Logic
                    if (email === 'admin@ezcart.com') {
                        this.state.user = { id: 'ADM001', nama: 'Administrator', email: email, role: 'Admin', saldo: 0 };
                        this.navigate('dashboard-admin');
                        this.toast('Login Berhasil', 'Selamat datang Admin', 'success');
                    } else {
                        this.state.user = { id: 'USR001', nama: 'Budi Pelanggan', email: email, role: 'User', saldo: 1500000 };
                        this.navigate('dashboard-user');
                        this.toast('Login Berhasil', 'Selamat datang di EZ-CART', 'success');
                    }
                }, 1000);
            },

            handleRegister(e) {
                e.preventDefault();
                this.showLoader(true);
                setTimeout(() => {
                    this.showLoader(false);
                    Swal.fire({
                        title: 'Registrasi Berhasil!',
                        text: 'Akun Anda telah tersimpan di Google Sheet.',
                        icon: 'success',
                        background: '#1e293b',
                        color: '#fff',
                        confirmButtonColor: '#10B981'
                    }).then(() => this.navigate('login'));
                }, 1500);
            },

            logout() {
                this.state.user = null;
                this.state.cart = [];
                this.navigate('landing');
                this.toast('Logout', 'Anda telah keluar dari sistem', 'info');
            },

            // --- FITUR AI GEMINI API ---
            
            async callGeminiAPI(prompt) {
                if (!apiKey) {
                    throw new Error("API Key tidak ditemukan.");
                }
                const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
                const payload = {
                    contents: [{ parts: [{ text: prompt }] }]
                };
                
                let retries = 5;
                let delay = 1000;
                
                for (let i = 0; i < retries; i++) {
                    try {
                        const response = await fetch(url, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });
                        if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                        const result = await response.json();
                        return result.candidates?.[0]?.content?.parts?.[0]?.text || "Maaf, AI tidak dapat memberikan respons saat ini.";
                    } catch (e) {
                        if (i === retries - 1) throw e;
                        await new Promise(res => setTimeout(res, delay));
                        delay *= 2; // Exponential backoff (1s, 2s, 4s, 8s, 16s)
                    }
                }
            },

            async askAIAssistant() {
                const { value: userQuery } = await Swal.fire({
                    title: '✨ Asisten Belanja AI',
                    input: 'text',
                    inputLabel: 'Tanyakan rekomendasi produk, menu, atau bantuan belanja',
                    inputPlaceholder: 'Contoh: Saya mau bikin kue ulang tahun, harus beli apa saja?',
                    showCancelButton: true,
                    confirmButtonText: 'Tanya',
                    cancelButtonText: 'Batal',
                    background: '#1e293b',
                    color: '#fff',
                    confirmButtonColor: '#10B981',
                    inputAttributes: {
                        style: 'color: white; background: rgba(255,255,255,0.05); border: 1px solid rgba(16,185,129,0.5);'
                    }
                });

                if (userQuery) {
                    this.showLoader(true);
                    try {
                        const prompt = `Anda adalah asisten belanja pintar yang sangat ramah di supermarket EZ-CART. Jawablah pertanyaan pelanggan berikut dengan informatif, bersemangat, dan gunakan bahasa Indonesia yang natural. Berikan rekomendasi spesifik jika memungkinkan. Pertanyaan pelanggan: "${userQuery}"`;
                        const aiResponse = await this.callGeminiAPI(prompt);
                        this.showLoader(false);
                        
                        Swal.fire({
                            title: '✨ Respons AI',
                            html: `<div class="text-left text-sm whitespace-pre-wrap leading-relaxed">${aiResponse}</div>`,
                            icon: 'info',
                            background: '#1e293b',
                            color: '#fff',
                            confirmButtonColor: '#10B981',
                            width: '600px'
                        });
                    } catch (error) {
                        this.showLoader(false);
                        this.toast('Koneksi AI Gagal', 'Gagal menghubungi asisten AI saat ini.', 'error');
                    }
                }
            },

            async generateRecipe() {
                if (this.state.cart.length === 0) {
                    this.toast('Keranjang Kosong', 'Scan dan tambahkan produk ke keranjang dulu ya!', 'warning');
                    return;
                }

                this.showLoader(true);
                const itemsStr = this.state.cart.map(item => `${item.nama} (${item.qty})`).join(', ');
                const prompt = `Saya adalah pelanggan di supermarket EZ-CART. Saat ini saya berencana membeli barang-barang berikut di keranjang belanja saya: ${itemsStr}. Tolong buatkan SATU ide resep masakan yang lezat atau cara kreatif untuk memanfaatkan kombinasi barang-barang ini. Buatlah penjelasan yang menarik, terstruktur, dan tidak terlalu panjang (maksimal 3 paragraf).`;

                try {
                    const aiResponse = await this.callGeminiAPI(prompt);
                    this.showLoader(false);
                    
                    Swal.fire({
                        title: '✨ Inspirasi AI dari Keranjangmu!',
                        html: `<div class="text-left text-sm whitespace-pre-wrap leading-relaxed">${aiResponse}</div>`,
                        icon: 'success',
                        background: '#1e293b',
                        color: '#fff',
                        confirmButtonColor: '#10B981',
                        width: '600px'
                    });
                } catch (error) {
                    this.showLoader(false);
                    this.toast('Koneksi AI Gagal', 'Gagal memuat ide resep dari AI.', 'error');
                }
            },

            // --- 4. CORE FEATURES (AI & RFID) ---
            renderUserDashboard() {
                document.getElementById('dashboardUserName').innerText = this.state.user.nama;
                document.getElementById('dashboardUserSaldo').innerText = this.formatRupiah(this.state.user.saldo);
                
                // Simulate AI Recommendations
                const aiGrid = document.getElementById('aiRecommendationsGrid');
                aiGrid.innerHTML = '';
                
                // Shuffle and pick 4 random products for "AI" recommendation
                const shuffled = [...MockDB.products].sort(() => 0.5 - Math.random());
                const recommended = shuffled.slice(0, 4);

                recommended.forEach(p => {
                    aiGrid.innerHTML += `
                        <div class="glass-card p-4 relative group cursor-pointer" onclick="app.toast('AI Detail', 'Membuka detail ${p.nama}', 'info')">
                            <div class="absolute top-2 right-2 bg-emerald-500 text-white text-[10px] px-2 py-1 rounded shadow-lg z-10 font-bold animate-pulse">
                                <i class="fas fa-bolt mr-1"></i> 98% Match
                            </div>
                            <div class="h-32 bg-slate-800/50 rounded-xl mb-4 flex items-center justify-center group-hover:bg-emerald-900/30 transition">
                                <i class="fas ${p.img} text-5xl text-gray-500 group-hover:text-emerald-400 transition"></i>
                            </div>
                            <p class="text-xs text-gray-400 mb-1">${p.kategori}</p>
                            <h4 class="font-semibold text-sm mb-2 truncate">${p.nama}</h4>
                            <p class="text-emerald-400 font-bold">${this.formatRupiah(p.harga)}</p>
                        </div>
                    `;
                });
            },

            simulateRFIDScan() {
                if(!this.state.user || this.state.user.role === 'Admin') {
                    this.toast('Akses Ditolak', 'Silahkan login sebagai pelanggan untuk scan produk', 'warning');
                    return;
                }

                // Show fake scanning UI
                Swal.fire({
                    title: 'Memindai RFID...',
                    html: '<div class="text-emerald-500 text-6xl mt-4 animate-ping"><i class="fas fa-wifi"></i></div>',
                    showConfirmButton: false,
                    background: '#1e293b',
                    color: '#fff',
                    timer: 1500,
                    timerProgressBar: true
                }).then(() => {
                    // Random product detected
                    const randomProduct = MockDB.products[Math.floor(Math.random() * MockDB.products.length)];
                    this.addToCart(randomProduct);
                });
            },

            addToCart(product) {
                const existing = this.state.cart.find(item => item.id === product.id);
                if(existing) {
                    existing.qty += 1;
                } else {
                    this.state.cart.push({ ...product, qty: 1 });
                }
                
                this.toast('Produk Terdeteksi (RFID)', `${product.nama} masuk ke keranjang.`, 'success');
                this.updateNavbar();
                
                if(this.state.currentView === 'cart') {
                    this.renderCart();
                }
            },

            renderCart() {
                const container = document.getElementById('cartItemsContainer');
                
                if (this.state.cart.length === 0) {
                    container.innerHTML = `
                        <div class="glass-card p-12 text-center text-gray-400">
                            <i class="fas fa-box-open text-6xl mb-4 opacity-50"></i>
                            <p>Keranjang kosong. Mulai scan RFID produk atau tekan tombol <i class="fas fa-wifi text-emerald-400 mx-1"></i>.</p>
                        </div>`;
                    this.updateCartSummary(0, 0);
                    return;
                }

                let html = '';
                let subtotal = 0;
                let totalItems = 0;

                this.state.cart.forEach((item, index) => {
                    const itemTotal = item.harga * item.qty;
                    subtotal += itemTotal;
                    totalItems += item.qty;

                    html += `
                        <div class="glass-card p-4 flex items-center relative overflow-hidden">
                            <!-- Fake RFID Wave BG -->
                            <div class="absolute left-0 top-0 w-2 h-full bg-emerald-500/50"></div>
                            
                            <div class="w-16 h-16 bg-slate-800 rounded-lg flex items-center justify-center mr-4">
                                <i class="fas ${item.img} text-2xl text-emerald-400"></i>
                            </div>
                            <div class="flex-grow">
                                <h4 class="font-bold text-lg">${item.nama}</h4>
                                <div class="text-xs text-gray-400 mb-1">RFID: ${item.rfid} | Kategori: ${item.kategori}</div>
                                <div class="text-emerald-400 font-semibold">${this.formatRupiah(item.harga)}</div>
                            </div>
                            <div class="flex items-center space-x-4">
                                <div class="flex items-center glass rounded-lg px-2 py-1">
                                    <button onclick="app.updateQty(${index}, -1)" class="text-gray-400 hover:text-white px-2">-</button>
                                    <span class="px-2 font-bold w-6 text-center">${item.qty}</span>
                                    <button onclick="app.updateQty(${index}, 1)" class="text-gray-400 hover:text-white px-2">+</button>
                                </div>
                                <div class="font-bold w-28 text-right">${this.formatRupiah(itemTotal)}</div>
                                <button onclick="app.removeItem(${index})" class="text-red-400 hover:text-red-300 p-2"><i class="fas fa-trash"></i></button>
                            </div>
                        </div>
                    `;
                });

                container.innerHTML = html;
                this.updateCartSummary(subtotal, totalItems);
            },

            updateQty(index, change) {
                const item = this.state.cart[index];
                if (item.qty + change > 0) {
                    item.qty += change;
                } else {
                    this.state.cart.splice(index, 1);
                }
                this.renderCart();
                this.updateNavbar();
            },

            removeItem(index) {
                this.state.cart.splice(index, 1);
                this.renderCart();
                this.updateNavbar();
            },

            updateCartSummary(subtotal, totalItems) {
                const tax = subtotal * 0.11; // 11% PPN
                const discount = subtotal > 1000000 ? 50000 : 0; // AI Logic simple disc
                const grandTotal = (subtotal + tax) - discount;

                document.getElementById('cartTotalItems').innerText = totalItems;
                document.getElementById('cartSubtotal').innerText = this.formatRupiah(subtotal);
                document.getElementById('cartTax').innerText = this.formatRupiah(tax);
                document.getElementById('cartDiscount').innerText = `- ${this.formatRupiah(discount)}`;
                document.getElementById('cartGrandTotal').innerText = this.formatRupiah(grandTotal);
                
                // Simpan grand total sementara untuk payment page
                this.currentGrandTotal = grandTotal;

                const btn = document.getElementById('btnCheckout');
                if (totalItems > 0) {
                    btn.removeAttribute('disabled');
                    btn.classList.remove('opacity-50', 'cursor-not-allowed');
                } else {
                    btn.setAttribute('disabled', 'true');
                    btn.classList.add('opacity-50', 'cursor-not-allowed');
                }
            },

            // --- 5. PAYMENT & TRANSACTIONS ---
            processPayment() {
                const method = document.querySelector('input[name="payment_method"]:checked').value;
                this.showLoader(true);

                // Simulate Gas Save Transaction
                setTimeout(() => {
                    this.showLoader(false);
                    const trxId = 'TRX' + new Date().getTime();
                    
                    // Save to mock DB
                    MockDB.transactions.push({
                        id: trxId,
                        tanggal: new Date().toLocaleString('id-ID'),
                        items: [...this.state.cart],
                        total: this.currentGrandTotal,
                        metode: method,
                        status: 'Sukses'
                    });

                    // Clear cart
                    this.state.cart = [];
                    this.updateNavbar();

                    Swal.fire({
                        title: 'Pembayaran Berhasil!',
                        text: `Transaksi ${trxId} telah tersimpan di Google Sheet.`,
                        icon: 'success',
                        html: `
                            <p class="mb-4">Gerbang akan otomatis terbuka.</p>
                            <div class="bg-white p-4 rounded-xl inline-block shadow-lg">
                                <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${trxId}" alt="Receipt QR">
                            </div>
                            <p class="text-xs text-gray-500 mt-2">Scan untuk E-Receipt</p>
                        `,
                        background: '#1e293b',
                        color: '#fff',
                        confirmButtonColor: '#10B981'
                    }).then(() => this.navigate('history'));

                }, 2000);
            },

            renderHistory() {
                const tbody = document.getElementById('historyTableBody');
                if (MockDB.transactions.length === 0) {
                    tbody.innerHTML = `<tr><td colspan="7" class="p-8 text-center text-gray-400">Belum ada riwayat transaksi</td></tr>`;
                    return;
                }

                let html = '';
                // Reverse to show latest first
                [...MockDB.transactions].reverse().forEach(trx => {
                    let itemsHtml = trx.items.map(i => `${i.nama} (${i.qty}x)`).join('<br>');
                    html += `
                        <tr class="hover:bg-white/5 transition">
                            <td class="p-4 font-mono text-emerald-400 text-sm">${trx.id}</td>
                            <td class="p-4 text-sm text-gray-300">${trx.tanggal}</td>
                            <td class="p-4 text-sm text-gray-300 text-xs">${itemsHtml}</td>
                            <td class="p-4 font-bold">${this.formatRupiah(trx.total)}</td>
                            <td class="p-4 text-sm"><span class="glass px-2 py-1 rounded text-xs">${trx.metode}</span></td>
                            <td class="p-4"><span class="bg-emerald-500/20 text-emerald-400 px-2 py-1 rounded text-xs border border-emerald-500/30">${trx.status}</span></td>
                            <td class="p-4 text-center">
                                <button class="text-blue-400 hover:text-blue-300 p-1" title="Cetak Struk"><i class="fas fa-print"></i></button>
                            </td>
                        </tr>
                    `;
                });
                tbody.innerHTML = html;
            },

            // --- 6. ADMIN DASHBOARD ---
            renderAdminDashboard() {
                // Populate Table
                const tbody = document.getElementById('adminProductsTable');
                let html = '';
                MockDB.products.forEach(p => {
                    html += `
                        <tr class="hover:bg-white/5 border-b border-gray-700/50">
                            <td class="py-3 font-mono text-xs text-gray-400">${p.rfid}</td>
                            <td class="py-3 font-medium flex items-center"><i class="fas ${p.img} text-emerald-500 mr-2"></i> ${p.nama}</td>
                            <td class="py-3 text-gray-400">${p.kategori}</td>
                            <td class="py-3 text-emerald-400">${this.formatRupiah(p.harga)}</td>
                            <td class="py-3">${p.stok} <span class="text-xs text-gray-500">pcs</span></td>
                            <td class="py-3 text-right">
                                <button class="text-blue-400 hover:text-blue-300 mr-2"><i class="fas fa-edit"></i></button>
                                <button class="text-red-400 hover:text-red-300"><i class="fas fa-trash"></i></button>
                            </td>
                        </tr>
                    `;
                });
                tbody.innerHTML = html;

                // Init Charts (Chart.js)
                this.initCharts();
            },
            
            // --- FUNGSI TAMBAH PRODUK ---
            async tambahProduk() {
                const { value: formValues } = await Swal.fire({
                    title: 'Tambah Produk Baru',
                    html: `
                        <div class="flex flex-col gap-4 text-left mt-4">
                            <div>
                                <label class="text-sm text-gray-300">Nama Produk</label>
                                <input id="swal-nama" class="glass-input w-full px-4 py-2 rounded-xl mt-1" placeholder="Contoh: Susu UHT 1L">
                            </div>
                            <div>
                                <label class="text-sm text-gray-300">Kategori</label>
                                <select id="swal-kategori" class="glass-input w-full px-4 py-2 rounded-xl mt-1 bg-[#1e293b]">
                                    <option value="Makanan & Minuman">Makanan & Minuman</option>
                                    <option value="Elektronik">Elektronik</option>
                                    <option value="Aksesoris">Aksesoris</option>
                                    <option value="Lainnya">Lainnya</option>
                                </select>
                            </div>
                            <div>
                                <label class="text-sm text-gray-300">Harga (Rp)</label>
                                <input id="swal-harga" type="number" class="glass-input w-full px-4 py-2 rounded-xl mt-1" placeholder="Contoh: 15000">
                            </div>
                            <div>
                                <label class="text-sm text-gray-300">Stok</label>
                                <input id="swal-stok" type="number" class="glass-input w-full px-4 py-2 rounded-xl mt-1" placeholder="Contoh: 50">
                            </div>
                        </div>
                    `,
                    focusConfirm: false,
                    background: '#1e293b',
                    color: '#fff',
                    showCancelButton: true,
                    confirmButtonText: 'Simpan',
                    cancelButtonText: 'Batal',
                    confirmButtonColor: '#10B981',
                    preConfirm: () => {
                        const nama = document.getElementById('swal-nama').value;
                        const kategori = document.getElementById('swal-kategori').value;
                        const harga = document.getElementById('swal-harga').value;
                        const stok = document.getElementById('swal-stok').value;

                        if (!nama || !harga || !stok) {
                            Swal.showValidationMessage('Semua kolom harus diisi!');
                            return false;
                        }

                        return { nama, kategori, harga: parseInt(harga), stok: parseInt(stok) };
                    }
                });

                if (formValues) {
                    this.showLoader(true);
                    
                    // Simulasi delay penyimpanan API
                    setTimeout(() => {
                        this.showLoader(false);
                        
                        // Generate ID dan RFID otomatis berdasarkan jumlah produk
                        const newNum = MockDB.products.length + 1;
                        const newProduct = {
                            id: 'P' + newNum.toString().padStart(3, '0'),
                            rfid: 'RF-100' + newNum,
                            nama: formValues.nama,
                            kategori: formValues.kategori,
                            harga: formValues.harga,
                            stok: formValues.stok,
                            img: 'fa-box' // Icon default untuk produk baru
                        };

                        // Tambahkan ke database mock
                        MockDB.products.push(newProduct);
                        
                        // Render ulang tabel di Admin Dashboard
                        this.renderAdminDashboard();
                        
                        // Tampilkan notifikasi sukses
                        this.toast('Berhasil', 'Produk baru berhasil ditambahkan.', 'success');
                    }, 800);
                }
            },

            initCharts() {
                // Hancurkan chart lama jika ada agar tidak glitch saat re-render
                if(this.salesChartInstance) this.salesChartInstance.destroy();
                if(this.catChartInstance) this.catChartInstance.destroy();

                Chart.defaults.color = '#94a3b8';
                Chart.defaults.font.family = 'Poppins';

                // Line Chart
                const ctxSales = document.getElementById('salesChart').getContext('2d');
                this.salesChartInstance = new Chart(ctxSales, {
                    type: 'line',
                    data: {
                        labels: ['Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab', 'Min'],
                        datasets: [{
                            label: 'Pendapatan (Juta Rp)',
                            data: [12, 19, 15, 25, 22, 30, 28],
                            borderColor: '#10B981',
                            backgroundColor: 'rgba(16, 185, 129, 0.1)',
                            borderWidth: 3,
                            tension: 0.4,
                            fill: true,
                            pointBackgroundColor: '#0F172A',
                            pointBorderColor: '#10B981',
                            pointBorderWidth: 2,
                            pointRadius: 4
                        }]
                    },
                    options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { grid: { color: 'rgba(255,255,255,0.05)' } }, x: { grid: { display: false } } } }
                });

                // Doughnut Chart
                const ctxCat = document.getElementById('categoryChart').getContext('2d');
                this.catChartInstance = new Chart(ctxCat, {
                    type: 'doughnut',
                    data: {
                        labels: ['Elektronik', 'Makanan', 'Minuman', 'Lainnya'],
                        datasets: [{
                            data: [45, 25, 20, 10],
                            backgroundColor: ['#10B981', '#3B82F6', '#8B5CF6', '#F59E0B'],
                            borderWidth: 0,
                            hoverOffset: 4
                        }]
                    },
                    options: { responsive: true, cutout: '75%', plugins: { legend: { position: 'bottom', labels: { boxWidth: 12 } } } }
                });
            },

            // --- 7. UTILITIES ---
            formatRupiah(number) {
                return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(number);
            },

            showLoader(show) {
                const loader = document.getElementById('loader');
                if (show) {
                    loader.style.display = 'flex';
                    setTimeout(() => loader.style.opacity = '1', 10);
                } else {
                    loader.style.opacity = '0';
                    setTimeout(() => loader.style.display = 'none', 500);
                }
            },

            toast(title, text, icon) {
                Swal.fire({
                    toast: true,
                    position: 'top-end',
                    icon: icon,
                    title: title,
                    text: text,
                    showConfirmButton: false,
                    timer: 3000,
                    timerProgressBar: true,
                    background: '#1e293b',
                    color: '#fff',
                    iconColor: icon === 'success' ? '#10B981' : undefined
                });
            }
        };

        // Update payment total display dynamically
        document.getElementById('view-payment').addEventListener('DOMNodeInserted', () => {
            const amountEl = document.getElementById('paymentTotalAmount');
            if(amountEl && app.currentGrandTotal) {
                amountEl.innerText = app.formatRupiah(app.currentGrandTotal);
            }
        });

        // Simulating Realtime RFID Scan Counter on Admin Dashboard
        setInterval(() => {
            const counter = document.getElementById('adminRfidCounter');
            if(counter && app.state.currentView === 'dashboard-admin') {
                let current = parseInt(counter.innerText.replace(/,/g, ''));
                counter.innerText = (current + Math.floor(Math.random() * 3)).toLocaleString();
            }
        }, 3000);

        // Initialize App
        window.onload = () => {
            app.showLoader(false);
            app.updateNavbar();
            // Start at landing page
            app.navigate('landing');
        };

    </script>
</body>
</html>
