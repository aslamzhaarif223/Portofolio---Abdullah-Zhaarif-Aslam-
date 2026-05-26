```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio | Abdullah Zhaarif Aslam</title>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <!-- Playfair Display untuk kesan formal pada Heading, Inter untuk teks biasa -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
    
    <!-- FontAwesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Tailwind CSS (via CDN untuk single file) -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Konfigurasi Tema Tailwind -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#1e3a8a', // blue-900 (Navy Formal)
                        secondary: '#475569', // slate-600
                        accent: '#f8fafc', // slate-50
                        dark: '#0f172a', // slate-900
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-accent font-sans text-secondary antialiased selection:bg-primary selection:text-white">

    <!-- Navbar -->
    <nav class="fixed w-full bg-white/90 backdrop-blur-sm z-50 border-b border-gray-200 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex-shrink-0 flex items-center">
                    <span class="font-serif font-bold text-2xl text-primary tracking-wider">AZA.</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#beranda" class="text-sm font-medium text-gray-700 hover:text-primary transition-colors">Beranda</a>
                    <a href="#profil" class="text-sm font-medium text-gray-700 hover:text-primary transition-colors">Profil</a>
                    <a href="#pengalaman" class="text-sm font-medium text-gray-700 hover:text-primary transition-colors">Pengalaman</a>
                    <a href="#kemampuan" class="text-sm font-medium text-gray-700 hover:text-primary transition-colors">Kemampuan</a>
                    <a href="#sertifikasi" class="text-sm font-medium text-gray-700 hover:text-primary transition-colors">Sertifikasi</a>
                </div>
                <!-- Mobile menu button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-gray-700 hover:text-primary focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-gray-100 px-4 pt-2 pb-4 space-y-1 shadow-lg">
            <a href="#beranda" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-primary">Beranda</a>
            <a href="#profil" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-primary">Profil</a>
            <a href="#pengalaman" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-primary">Pengalaman</a>
            <a href="#kemampuan" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-primary">Kemampuan</a>
            <a href="#sertifikasi" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-primary">Sertifikasi</a>
        </div>
    </nav>

    <!-- Header / Hero Section -->
    <header id="beranda" class="pt-32 pb-16 md:pt-40 md:pb-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col-reverse md:flex-row items-center justify-between gap-12">
        <div class="md:w-3/5 text-center md:text-left">
            <p class="text-primary font-medium tracking-widest uppercase text-sm mb-3">Selamat Datang di Portofolio Saya</p>
            <h1 class="font-serif text-4xl md:text-5xl lg:text-6xl font-bold text-dark leading-tight mb-4">
                Abdullah <br class="hidden md:block"/>Zhaarif Aslam
            </h1>
            <h2 class="text-xl md:text-2xl text-gray-600 font-light mb-6 border-l-4 border-primary pl-4 inline-block md:block md:mx-0 mx-auto">
                Industrial Control & Automation Engineer
            </h2>
            <p class="text-gray-600 mb-8 leading-relaxed max-w-lg mx-auto md:mx-0">
                Lulusan Teknik Elektronika Industri yang memiliki dedikasi tinggi pada bidang otomasi sistem kendali industri dan Programmable Logic Controller (PLC).
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
                <a href="#kontak" class="bg-primary hover:bg-blue-800 text-white px-8 py-3 rounded-sm font-medium transition-colors shadow-md">
                    Hubungi Saya
                </a>
                <a href="#profil" class="bg-white border border-gray-300 hover:bg-gray-50 text-dark px-8 py-3 rounded-sm font-medium transition-colors">
                    Lihat Profil
                </a>
            </div>
        </div>
        <div class="md:w-2/5 flex justify-center">
            <!-- Menampilkan foto yang dilampirkan -->
            <div class="relative">
                <div class="absolute inset-0 bg-primary translate-x-4 translate-y-4 -z-10"></div>
                <img src="1000718314.jpg" alt="Foto Abdullah Zhaarif Aslam" class="w-64 h-auto md:w-80 object-cover border-4 border-white shadow-xl" onerror="this.src='https://via.placeholder.com/400x500?text=Foto+Profil'">
            </div>
        </div>
    </header>

    <!-- Profil / Ringkasan Section -->
    <section id="profil" class="py-16 bg-white border-y border-gray-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="font-serif text-3xl font-bold text-dark mb-8 relative inline-block">
                Ringkasan Profesional
                <span class="absolute -bottom-2 left-1/2 transform -translate-x-1/2 w-16 h-1 bg-primary"></span>
            </h2>
            <p class="text-lg leading-relaxed text-gray-700">
                Saya merupakan lulusan sekolah vokasi kompetensi keahlian di bidang <strong>Teknik Elektronika Industri</strong> di SMK NEGERI 2 PASURUAN. Saya mempelajari otomasi sistem kendali industri semasa saya intern di perusahaan. Selama saya bersekolah, saya juga aktif lomba di bidang <em>industrial control</em> dan <em>Program Logic Controller</em>. Saya merupakan pribadi yang tidak mudah menyerah dan mau belajar hal baru.
            </p>
        </div>
    </section>

    <!-- Pengalaman & Pendidikan Section -->
    <section id="pengalaman" class="py-20 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            
            <!-- Pengalaman Kerja -->
            <div>
                <div class="flex items-center mb-8">
                    <i class="fas fa-briefcase text-2xl text-primary mr-4"></i>
                    <h2 class="font-serif text-3xl font-bold text-dark">Pengalaman</h2>
                </div>
                
                <div class="relative border-l border-gray-300 ml-3 pl-8 pb-8">
                    <div class="absolute w-4 h-4 bg-primary rounded-full -left-[8.5px] top-1"></div>
                    <span class="text-sm font-medium text-primary tracking-wider uppercase">Juli 2026 - Desember 2026</span>
                    <h3 class="text-xl font-bold text-dark mt-1">Automation and Instrumental Control Engineer (Internship)</h3>
                    <h4 class="text-md text-gray-600 font-medium mb-4">PT. Syngenta Seed Indonesia</h4>
                    <ul class="list-disc ml-5 space-y-2 text-gray-700">
                        <li>Instrumentasi dan kalibrasi alat ukur Laboratorium</li>
                        <li>Automatisasi sistem mesin produksi berbasis PLC & SCADA</li>
                        <li>Pengetahuan dan penerapan 5S/5R di area kerja</li>
                        <li>Instalasi listrik gedung</li>
                        <li>Perawatan motor 1 phase & 3 phase</li>
                    </ul>
                </div>
            </div>

            <!-- Pendidikan -->
            <div>
                <div class="flex items-center mb-8">
                    <i class="fas fa-graduation-cap text-2xl text-primary mr-4"></i>
                    <h2 class="font-serif text-3xl font-bold text-dark">Pendidikan</h2>
                </div>
                
                <div class="relative border-l border-gray-300 ml-3 pl-8 pb-8">
                    <div class="absolute w-4 h-4 bg-primary rounded-full -left-[8.5px] top-1"></div>
                    <span class="text-sm font-medium text-primary tracking-wider uppercase">Lulusan 2026</span>
                    <h3 class="text-xl font-bold text-dark mt-1">SMK Negeri 2 Kota Pasuruan</h3>
                    <p class="text-gray-700 mt-2">Kompetensi Keahlian: <strong>Teknik Elektronika Industri</strong></p>
                </div>
            </div>

        </div>
    </section>

    <!-- Kemampuan Section -->
    <section id="kemampuan" class="py-20 bg-dark text-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="font-serif text-3xl font-bold text-center mb-16 relative inline-block w-full">
                Keahlian & Kemampuan
                <span class="absolute -bottom-4 left-1/2 transform -translate-x-1/2 w-16 h-1 bg-primary"></span>
            </h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <!-- Hard Skills -->
                <div class="bg-white/5 p-8 border border-white/10 rounded-sm">
                    <h3 class="text-xl font-medium mb-6 text-blue-200 border-b border-white/10 pb-2"><i class="fas fa-microchip mr-2"></i> Kompetensi Teknis</h3>
                    <ul class="space-y-4">
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                            <span>Pengoperasian dan Pemrograman PLC (Programmable Logic Controller)</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                            <span>Memahami Sistem Otomasi Industri & SCADA</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                            <span>Instrumentasi & Kalibrasi Alat Ukur</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                            <span>Instalasi Listrik & Perawatan Motor (1 & 3 Phase)</span>
                        </li>
                    </ul>
                </div>

                <!-- Soft Skills & Languages -->
                <div class="bg-white/5 p-8 border border-white/10 rounded-sm">
                    <h3 class="text-xl font-medium mb-6 text-blue-200 border-b border-white/10 pb-2"><i class="fas fa-users mr-2"></i> Kompetensi Interpersonal & Bahasa</h3>
                    <div class="flex flex-wrap gap-3 mb-6">
                        <span class="px-4 py-2 bg-primary/30 text-white rounded-full text-sm border border-primary/50">Cepat Beradaptasi</span>
                        <span class="px-4 py-2 bg-primary/30 text-white rounded-full text-sm border border-primary/50">Komunikatif</span>
                        <span class="px-4 py-2 bg-primary/30 text-white rounded-full text-sm border border-primary/50">Kerjasama Tim</span>
                        <span class="px-4 py-2 bg-primary/30 text-white rounded-full text-sm border border-primary/50">Cepat Belajar & Berkembang</span>
                    </div>
                    <h4 class="text-md text-gray-400 mb-3 mt-6">Kemampuan Bahasa</h4>
                    <ul class="space-y-2">
                        <li class="flex items-center justify-between">
                            <span>Bahasa Indonesia</span>
                            <span class="text-sm font-medium text-primary bg-white px-2 py-1 rounded">Sangat Baik</span>
                        </li>
                        <li class="flex items-center justify-between">
                            <span>Bahasa Inggris</span>
                            <span class="text-sm font-medium text-primary bg-white px-2 py-1 rounded">Dasar/Menengah</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Sertifikasi & Lomba Section -->
    <section id="sertifikasi" class="py-20 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="font-serif text-3xl font-bold text-dark text-center mb-16 relative inline-block w-full">
                Sertifikasi & Pencapaian
                <span class="absolute -bottom-4 left-1/2 transform -translate-x-1/2 w-16 h-1 bg-primary"></span>
            </h2>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Sertifikat 1 -->
                <div class="border border-gray-200 p-8 hover:shadow-xl transition-shadow duration-300 bg-accent text-center flex flex-col justify-between">
                    <div>
                        <div class="w-16 h-16 bg-blue-100 text-primary rounded-full flex items-center justify-center mx-auto mb-6">
                            <i class="fas fa-medal text-2xl"></i>
                        </div>
                        <span class="text-sm text-gray-500 font-medium">Tahun 2025</span>
                        <h3 class="text-lg font-bold text-dark mt-2 mb-4">Lomba Kompetensi Siswa DIKMEN Provinsi Jawa Timur</h3>
                        <p class="text-gray-600 text-sm">Bidang Lomba: Industrial Control</p>
                    </div>
                </div>

                <!-- Sertifikat 2 -->
                <div class="border border-gray-200 p-8 hover:shadow-xl transition-shadow duration-300 bg-accent text-center flex flex-col justify-between">
                    <div>
                        <div class="w-16 h-16 bg-blue-100 text-primary rounded-full flex items-center justify-center mx-auto mb-6">
                            <i class="fas fa-certificate text-2xl"></i>
                        </div>
                        <span class="text-sm text-gray-500 font-medium">Desember 2024</span>
                        <h3 class="text-lg font-bold text-dark mt-2 mb-4">Automation Week VII PLC Competition</h3>
                        <p class="text-gray-600 text-sm">Politeknik Perkapalan Negeri Surabaya</p>
                    </div>
                </div>

                <!-- Sertifikat 3 -->
                <div class="border border-gray-200 p-8 hover:shadow-xl transition-shadow duration-300 bg-accent text-center flex flex-col justify-between">
                    <div>
                        <div class="w-16 h-16 bg-blue-100 text-primary rounded-full flex items-center justify-center mx-auto mb-6">
                            <i class="fas fa-award text-2xl"></i>
                        </div>
                        <span class="text-sm text-gray-500 font-medium">November 2024</span>
                        <h3 class="text-lg font-bold text-dark mt-2 mb-4">PLC Competition Maestro Fest</h3>
                        <p class="text-gray-600 text-sm">Politeknik Astra Jakarta</p>
                    </div>
                </div>
            </div>

            <!-- Catatan Lomba Tambahan -->
            <div class="mt-12 bg-gray-50 border-l-4 border-primary p-6">
                <h4 class="font-bold text-dark mb-2">Riwayat Kompetisi Lainnya:</h4>
                <p class="text-gray-700 text-sm">Turut berpartisipasi dalam Lomba berbahasa inggris (News Anchor) dan Lomba Otomasi & Instrumentasi PLC.</p>
            </div>
        </div>
    </section>

    <!-- Footer / Kontak -->
    <footer id="kontak" class="bg-dark text-white border-t-4 border-primary pt-16 pb-8">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 border-b border-white/10 pb-12 mb-8">
                
                <div>
                    <h2 class="font-serif text-3xl font-bold mb-6">Tertarik untuk berkolaborasi?</h2>
                    <p class="text-gray-400 mb-8 max-w-md">Saya siap untuk mendiskusikan peluang karir, proyek otomasi, maupun kolaborasi profesional lainnya.</p>
                </div>
                
                <div class="flex flex-col space-y-4">
                    <a href="mailto:aslamzhaarif223@gmail.com" class="flex items-center p-4 bg-white/5 border border-white/10 hover:bg-white/10 transition-colors rounded-sm group">
                        <div class="w-12 h-12 bg-primary flex items-center justify-center text-white mr-4 group-hover:scale-110 transition-transform">
                            <i class="fas fa-envelope text-xl"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-400">Email</p>
                            <p class="font-medium">aslamzhaarif223@gmail.com</p>
                        </div>
                    </a>
                    
                    <a href="https://wa.me/6285731901785" target="_blank" class="flex items-center p-4 bg-white/5 border border-white/10 hover:bg-white/10 transition-colors rounded-sm group">
                        <div class="w-12 h-12 bg-primary flex items-center justify-center text-white mr-4 group-hover:scale-110 transition-transform">
                            <i class="fab fa-whatsapp text-xl"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-400">Telepon / WhatsApp</p>
                            <p class="font-medium">+62 857-3190-1785</p>
                        </div>
                    </a>

                    <div class="flex items-center p-4 bg-white/5 border border-white/10 rounded-sm">
                        <div class="w-12 h-12 bg-transparent border border-white/20 flex items-center justify-center text-white mr-4">
                            <i class="fas fa-map-marker-alt text-xl"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-400">Alamat</p>
                            <p class="font-medium text-sm">Bugul Lor, Kec. Panggungrejo, Kota Pasuruan</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center text-sm text-gray-500">
                <p>&copy; 2026 Abdullah Zhaarif Aslam. Curriculum Vitae & Portfolio.</p>
            </div>
        </div>
    </footer>

    <!-- Script untuk Mobile Menu -->
    <script>
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });
    </script>
</body>
</html>

```
