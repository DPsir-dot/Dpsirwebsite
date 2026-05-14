<!DOCTYPE html>
<html lang="ne">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LearnWithDPSir - Online Math Education Nepal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .gradient-brand { background: linear-gradient(135deg, #0f172a 0%, #1e40af 100%); }
        .nav-link:hover { color: #fbbf24; transition: 0.3s; }
        .hidden-section { display: none; }
        .active-section { display: block; animation: fadeIn 0.6s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .card-hover:hover { transform: translateY(-5px); transition: all 0.3s ease; }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <nav class="gradient-brand text-white shadow-xl sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4 flex flex-wrap justify-between items-center">
            <div class="flex items-center space-x-3 cursor-pointer" onclick="showPage('home')">
                <div class="bg-yellow-400 p-2 rounded-lg">
                    <i class="fas fa-square-root-alt text-blue-900 text-2xl"></i>
                </div>
                <span class="text-2xl font-black tracking-tighter">LearnWith<span class="text-yellow-400">DPSir</span></span>
            </div>
            
            <div class="hidden md:flex space-x-8 font-semibold uppercase text-sm tracking-wide">
                <a href="javascript:void(0)" onclick="showPage('home')" class="nav-link">Home</a>
                <a href="javascript:void(0)" onclick="showPage('materials')" class="nav-link">Materials</a>
                <a href="javascript:void(0)" onclick="showPage('about')" class="nav-link">About Me</a>
                <a href="javascript:void(0)" onclick="showPage('contact')" class="nav-link">Contact</a>
            </div>

            <button class="md:hidden text-2xl p-2 focus:outline-none" id="menuBtn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
        
        <!-- Mobile Menu -->
        <div id="mobileMenu" class="hidden md:hidden bg-blue-950 p-6 space-y-4 text-center border-t border-blue-800">
            <a href="javascript:void(0)" onclick="showPage('home')" class="block text-lg font-medium">Home</a>
            <a href="javascript:void(0)" onclick="showPage('materials')" class="block text-lg font-medium">Materials</a>
            <a href="javascript:void(0)" onclick="showPage('about')" class="block text-lg font-medium">About Me</a>
            <a href="javascript:void(0)" onclick="showPage('contact')" class="block text-lg font-medium">Contact</a>
        </div>
    </nav>

    <div id="home" class="active-section">
        <header class="gradient-brand text-white py-24 px-4 text-center relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-full opacity-10 pointer-events-none">
                <i class="fas fa-plus absolute top-10 left-10 text-6xl"></i>
                <i class="fas fa-minus absolute bottom-10 right-20 text-6xl"></i>
                <i class="fas fa-divide absolute top-40 right-10 text-6xl"></i>
            </div>
            <h1 class="text-4xl md:text-7xl font-extrabold mb-0 leading-tight max-w-5xl mx-auto">
                <span class="text-yellow-400">LearnWithDPSir</span> सँगै प्रविधिको प्रयोग गरी गणित सिक्नुहोस् ।
            </h1>
        </header>

        <section class="container mx-auto px-4 py-16">
            <div class="flex flex-col md:flex-row justify-between items-end mb-12 border-b-2 border-gray-200 pb-4">
                <div>
                    <h2 class="text-3xl font-bold text-gray-900 uppercase">Latest Materials</h2>
                    <p class="text-blue-600 font-medium">भर्खरै थपिएका नयाँ सामग्रीहरू</p>
                </div>
                <button onclick="showPage('materials')" class="mt-4 md:mt-0 bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-full font-bold transition-all flex items-center gap-2">
                    सबै हेर्नुहोस् <i class="fas fa-arrow-right text-sm"></i>
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
                <!-- Latest Material 1 -->
                <div class="bg-white rounded-3xl shadow-xl overflow-hidden card-hover border border-gray-100">
                    <div class="h-64 bg-blue-50 flex items-center justify-center text-8xl text-blue-500">
                        <i class="fas fa-shapes animate-pulse"></i>
                    </div>
                    <div class="p-8">
                        <div class="flex justify-between items-center mb-4">
                            <span class="bg-blue-100 text-blue-700 text-xs font-black px-3 py-1 rounded-full uppercase tracking-widest">AI Simulation</span>
                            <span class="text-gray-400 text-xs font-bold uppercase tracking-widest"><i class="far fa-calendar-alt"></i> Today</span>
                        </div>
                        <h3 class="text-2xl font-bold mb-3 text-gray-800">Pythagoras Theorem AI Tool</h3>
                        <p class="text-gray-600 leading-relaxed">कक्षा १०: ज्यामिति। यो इन्टरएक्टिभ टुलबाट पाइथागोरस साध्यलाई प्रयोगात्मक रूपमा बुझ्नुहोस्।</p>
                        <button onclick="showPage('materials')" class="mt-6 w-full py-4 bg-gray-900 text-white rounded-2xl font-bold hover:bg-blue-700 transition">Try Simulation Now</button>
                    </div>
                </div>

                <!-- Latest Material 2 -->
                <div class="bg-white rounded-3xl shadow-xl overflow-hidden card-hover border border-gray-100">
                    <div class="h-64 bg-red-50 flex items-center justify-center text-8xl text-red-500">
                        <i class="fab fa-youtube"></i>
                    </div>
                    <div class="p-8">
                        <div class="flex justify-between items-center mb-4">
                            <span class="bg-red-100 text-red-700 text-xs font-black px-3 py-1 rounded-full uppercase tracking-widest">Video Lesson</span>
                            <span class="text-gray-400 text-xs font-bold uppercase tracking-widest"><i class="far fa-calendar-alt"></i> Yesterday</span>
                        </div>
                        <h3 class="text-2xl font-bold mb-3 text-gray-800">Class 9: Set Theory Explained</h3>
                        <p class="text-gray-600 leading-relaxed">नयाँ पाठ्यक्रम अनुसार समूह (Set) र भेन चित्रका सम्पूर्ण समस्याहरूको समाधान।</p>
                        <button onclick="showPage('materials')" class="mt-6 w-full py-4 bg-red-600 text-white rounded-2xl font-bold hover:bg-red-700 transition">Watch Video</button>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <div id="materials" class="hidden-section container mx-auto px-4 py-16">
        <div class="text-center mb-12">
            <h2 class="text-4xl font-black text-gray-900 mb-4 tracking-tight">शैक्षिक सामग्री लाइब्रेरी</h2>
            <div class="w-24 h-1 bg-yellow-400 mx-auto rounded-full"></div>
        </div>
        
        <!-- Search and Filters -->
        <div class="bg-white p-8 rounded-3xl shadow-lg mb-12 border border-gray-100">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div>
                    <label class="block text-sm font-bold text-gray-600 mb-2">कक्षा रोज्नुहोस् (Class)</label>
                    <select class="w-full p-4 border-2 border-gray-100 rounded-2xl bg-gray-50 focus:border-blue-400 outline-none transition">
                        <option>कक्षा १ - ५</option>
                        <option>कक्षा ६ - ८</option>
                        <option>कक्षा ९</option>
                        <option>कक्षा १०</option>
                    </select>
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-600 mb-2">विषय (Subject)</label>
                    <select class="w-full p-4 border-2 border-gray-100 rounded-2xl bg-gray-50 focus:border-blue-400 outline-none transition">
                        <option>अनिवार्य गणित (Comp. Math)</option>
                        <option>ऐच्छिक गणित (Opt. Math)</option>
                    </select>
                </div>
                <div class="flex items-end">
                    <button class="w-full bg-blue-600 text-white p-4 rounded-2xl hover:bg-blue-700 font-bold flex items-center justify-center gap-3 shadow-lg shadow-blue-200 transition">
                        <i class="fas fa-search"></i> सामग्री खोज्नुहोस्
                    </button>
                </div>
            </div>
        </div>

        <!-- Media Type Navigation -->
        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-6 mb-16">
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-blue-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-microchip text-3xl text-blue-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">AI Simulation</h4>
            </div>
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-red-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-play-circle text-3xl text-red-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">Videos</h4>
            </div>
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-emerald-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-file-pdf text-3xl text-emerald-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">PDF Files</h4>
            </div>
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-purple-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-microphone-alt text-3xl text-purple-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">Podcast</h4>
            </div>
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-amber-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-headphones text-3xl text-amber-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">Audio</h4>
            </div>
            <div class="bg-white p-6 rounded-2xl text-center shadow-sm border-b-4 border-pink-500 hover:shadow-xl hover:-translate-y-1 transition-all cursor-pointer">
                <i class="fas fa-images text-3xl text-pink-500 mb-3"></i>
                <h4 class="text-sm font-bold uppercase tracking-tighter">Images</h4>
            </div>
        </div>

        <div class="bg-white rounded-[2rem] shadow-2xl p-10 border border-gray-100 overflow-hidden relative">
            <div class="absolute top-0 right-0 p-4 bg-blue-100 rounded-bl-3xl text-blue-600 font-bold text-xs tracking-widest uppercase">
                Free Demo Simulation
            </div>
            <h3 class="text-3xl font-black mb-10 text-gray-900 flex items-center gap-4">
                <span class="bg-blue-600 text-white w-12 h-12 rounded-full flex items-center justify-center"><i class="fas fa-cube"></i></span>
                AI Simulation: Pythagoras Theorem
            </h3>
            
            <div class="flex flex-col lg:flex-row gap-16 items-center">
                <div class="flex-1 bg-slate-50 p-12 rounded-3xl border-4 border-white shadow-inner flex justify-center items-center min-h-[400px]" id="simContainer">
                    <svg width="300" height="300" viewBox="0 0 300 300" id="pythSvg" class="drop-shadow-2xl">
                        <path d="M 50 250 L 250 250 L 50 50 Z" fill="rgba(59, 130, 246, 0.15)" stroke="#1e40af" stroke-width="5" stroke-linejoin="round" />
                        <text x="140" y="275" font-size="16" font-weight="bold" fill="#1e40af">Base (b)</text>
                        <text x="20" y="160" font-size="16" font-weight="bold" fill="#1e40af" transform="rotate(-90, 20, 160)">Perp (p)</text>
                        <text x="160" y="140" font-size="16" font-weight="bold" fill="#1e40af" transform="rotate(-45, 160, 140)">Hyp (h)</text>
                    </svg>
                </div>
                <div class="flex-1 w-full space-y-8">
                    <div class="p-6 bg-blue-50 rounded-2xl border-l-8 border-blue-500">
                        <div class="flex justify-between items-center mb-4">
                            <label class="text-lg font-black text-blue-900 uppercase">Base (आधार): <span id="valB" class="text-blue-600 underline">200</span></label>
                        </div>
                        <input type="range" min="50" max="250" value="200" class="w-full h-3 bg-blue-200 rounded-lg appearance-none cursor-pointer accent-blue-600" id="baseInp">
                    </div>
                    <div class="p-6 bg-red-50 rounded-2xl border-l-8 border-red-500">
                        <div class="flex justify-between items-center mb-4">
                            <label class="text-lg font-black text-red-900 uppercase">Perp (लम्ब): <span id="valP" class="text-red-600 underline">200</span></label>
                        </div>
                        <input type="range" min="50" max="250" value="200" class="w-full h-3 bg-red-200 rounded-lg appearance-none cursor-pointer accent-red-600" id="perpInp">
                    </div>
                    <div class="p-10 bg-gray-900 text-white rounded-[2rem] shadow-2xl relative overflow-hidden group">
                        <div class="absolute inset-0 bg-blue-600 opacity-0 group-hover:opacity-10 transition-opacity"></div>
                        <p class="text-xl font-mono text-gray-400 mb-2">Formula: h² = p² + b²</p>
                        <p class="text-5xl font-black text-yellow-400" id="hypResult">h = 282.84</p>
                        <p class="mt-4 text-sm text-gray-400 italic font-light tracking-wide">Dynamic real-time calculation by LearnWithDPSir AI Engine</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="about" class="hidden-section container mx-auto px-4 py-20">
        <div class="max-w-4xl mx-auto bg-white rounded-[3rem] shadow-2xl overflow-hidden border border-gray-100">
            <div class="md:flex">
                <div class="md:w-1/3 gradient-brand p-12 text-center text-white flex flex-col justify-center">
                    <img src="https://placehold.co/200x200/fbbf24/1e40af?text=DP+Sir" class="w-40 h-40 rounded-full mx-auto mb-6 shadow-2xl border-8 border-white/20 object-cover">
                    <h3 class="text-2xl font-black mb-1">DP Sir</h3>
                    <p class="text-yellow-400 font-bold text-sm tracking-widest uppercase">Math Educator</p>
                </div>
                <div class="md:w-2/3 p-12">
                    <h2 class="text-4xl font-black mb-8 text-gray-900">मेरो बारेमा (About Me)</h2>
                    <div class="space-y-6 text-lg text-gray-600 leading-relaxed">
                        <p>नमस्ते! म <span class="font-bold text-blue-600">DP Sir</span>, एक उत्साहित गणित शिक्षक र डिजिटल एजुकेटर हुँ। मेरो मुख्य उद्देश्य भनेको नेपालका विद्यार्थीहरूका लागि गणितलाई एउटा "डरलाग्दो" विषयबाट "रमाइलो" विषयमा परिवर्तन गर्नु हो।</p>
                        <p>यस <span class="font-bold">LearnWithDPSir</span> प्ल्याटफर्म मार्फत म CDC को नयाँ पाठ्यक्रममा आधारित रहेर AI सिमुलेशन, भिडियो लेक्चर र प्रयोगात्मक सामग्रीहरू प्रदान गर्दछु।</p>
                    </div>
                    <div class="mt-12 flex gap-6">
                        <a href="#" class="w-14 h-14 bg-blue-600 text-white rounded-2xl flex items-center justify-center text-2xl hover:bg-blue-700 transition shadow-lg shadow-blue-100"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="w-14 h-14 bg-red-600 text-white rounded-2xl flex items-center justify-center text-2xl hover:bg-red-700 transition shadow-lg shadow-red-100"><i class="fab fa-youtube"></i></a>
                        <a href="#" class="w-14 h-14 bg-blue-900 text-white rounded-2xl flex items-center justify-center text-2xl hover:bg-blue-950 transition shadow-lg shadow-blue-200"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="contact" class="hidden-section container mx-auto px-4 py-20">
        <div class="max-w-2xl mx-auto bg-white p-12 rounded-[3rem] shadow-2xl border border-gray-100 relative">
            <div class="text-center mb-10">
                <h2 class="text-4xl font-black text-gray-900 mb-2">सम्पर्क फारम</h2>
                <p class="text-gray-500 font-medium italic">कुनै जिज्ञासा वा सल्लाह भएमा मलाई सन्देश पठाउनुहोस्</p>
            </div>
            <form onsubmit="handleContact(event)" class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-xs font-black uppercase text-gray-500 mb-2 ml-1">पुरा नाम</label>
                        <input type="text" required placeholder="तपाईँको नाम" class="w-full p-4 border-2 border-gray-100 rounded-2xl bg-gray-50 focus:border-blue-400 outline-none transition font-medium">
                    </div>
                    <div>
                        <label class="block text-xs font-black uppercase text-gray-500 mb-2 ml-1">ईमेल</label>
                        <input type="email" required placeholder="ईमेल ठेगाना" class="w-full p-4 border-2 border-gray-100 rounded-2xl bg-gray-50 focus:border-blue-400 outline-none transition font-medium">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-black uppercase text-gray-500 mb-2 ml-1">तपाईँको सन्देश</label>
                    <textarea rows="5" required placeholder="आफ्नो कुरा यहाँ लेख्नुहोस्..." class="w-full p-4 border-2 border-gray-100 rounded-2xl bg-gray-50 focus:border-blue-400 outline-none transition font-medium"></textarea>
                </div>
                <button type="submit" class="w-full py-5 gradient-brand text-white font-black rounded-2xl hover:shadow-2xl hover:-translate-y-1 transition-all uppercase tracking-widest text-lg">
                    सन्देश पठाउनुहोस् <i class="fas fa-paper-plane ml-2"></i>
                </button>
            </form>
            <div id="msgConfirm" class="hidden mt-8 p-6 bg-emerald-100 text-emerald-700 text-center rounded-2xl font-black shadow-inner">
                तपाईँको सन्देश सफलतापूर्वक पठाइयो! धन्यवाद।
            </div>
        </div>
    </div>

    <footer class="bg-slate-950 text-slate-400 py-16 mt-20 border-t-8 border-yellow-400">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-16 mb-12 text-center md:text-left">
                <div>
                    <div class="flex items-center justify-center md:justify-start space-x-3 mb-6">
                        <div class="bg-yellow-400 p-2 rounded-lg">
                            <i class="fas fa-square-root-alt text-blue-900 text-xl"></i>
                        </div>
                        <span class="text-2xl font-black text-white">LearnWith<span class="text-yellow-400">DPSir</span></span>
                    </div>
                    <p class="leading-relaxed font-medium">नेपालको आधुनिक डिजिटल गणित शिक्षाको सारथि। कक्षा १ देखि १० सम्मका उत्कृष्ट सामग्रीहरू।</p>
                </div>
                <div>
                    <h4 class="text-white font-black text-lg mb-6 uppercase tracking-widest">Quick Links</h4>
                    <ul class="space-y-4 font-bold">
                        <li><a href="#" onclick="showPage('home')" class="hover:text-yellow-400 transition">Home</a></li>
                        <li><a href="#" onclick="showPage('materials')" class="hover:text-yellow-400 transition">Materials Library</a></li>
                        <li><a href="#" onclick="showPage('about')" class="hover:text-yellow-400 transition">About DP Sir</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-white font-black text-lg mb-6 uppercase tracking-widest">Connect</h4>
                    <p class="mb-4">Kathmandu, Nepal</p>
                    <p class="mb-6 font-bold text-white">Email: info@learnwithdpsir.edu.np</p>
                    <div class="flex justify-center md:justify-start gap-4">
                        <a href="#" class="text-2xl hover:text-white transition"><i class="fab fa-facebook"></i></a>
                        <a href="#" class="text-2xl hover:text-white transition"><i class="fab fa-youtube"></i></a>
                        <a href="#" class="text-2xl hover:text-white transition"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
            </div>
            <div class="pt-12 border-t border-slate-900 text-center">
                <p class="text-xs font-black uppercase tracking-[0.3em]">LearnWithDPSir © 2026 | All Rights Reserved</p>
            </div>
        </div>
    </footer>

    <script>
        // NAVIGATION LOGIC
        function showPage(id) {
            document.querySelectorAll('.active-section, .hidden-section').forEach(sec => {
                sec.classList.remove('active-section');
                sec.classList.add('hidden-section');
            });
            const active = document.getElementById(id);
            active.classList.remove('hidden-section');
            active.classList.add('active-section');
            
            // Scroll to top
            window.scrollTo({top: 0, behavior: 'smooth'});
            
            // Hide Mobile Menu
            document.getElementById('mobileMenu').classList.add('hidden');
        }

        // MOBILE MENU TOGGLE
        document.getElementById('menuBtn').onclick = () => {
            document.getElementById('mobileMenu').classList.toggle('hidden');
        };

        // FORM SUBMISSION
        function handleContact(e) {
            e.preventDefault();
            const msg = document.getElementById('msgConfirm');
            msg.classList.remove('hidden');
            e.target.reset();
            setTimeout(() => {
                msg.classList.add('hidden');
            }, 5000);
        }

        const baseInp = document.getElementById('baseInp');
        const perpInp = document.getElementById('perpInp');
        const pythSvg = document.getElementById('pythSvg');

        function updateSimulation() {
            const b = parseInt(baseInp.value);
            const p = parseInt(perpInp.value);
            const h = Math.sqrt(p*p + b*b).toFixed(2);

            document.getElementById('valB').innerText = b;
            document.getElementById('valP').innerText = p;
            document.getElementById('hypResult').innerText = `h = ${h}`;

            // Path Origin: (50, 250)
            const baseX = 50 + b;
            const perpY = 250 - p;
            
            const triangle = pythSvg.querySelector('path');
            triangle.setAttribute('d', `M 50 250 L ${baseX} 250 L 50 ${perpY} Z`);
        }

        baseInp.oninput = updateSimulation;
        perpInp.oninput = updateSimulation;

        // Auto-run on load
        window.onload = updateSimulation;
    </script>
</body>
</html>
