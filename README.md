<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NMZ Web Design - Professional Website Design</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
    body {
      box-sizing: border-box;
    }
    
    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-20px); }
    }
    
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    
    .fade-in-up {
      animation: fadeInUp 0.8s ease-out forwards;
    }
    
    .float-animation {
      animation: float 6s ease-in-out infinite;
    }
    
    .pulse-animation {
      animation: pulse 2s ease-in-out infinite;
    }
    
    .gradient-bg {
      background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
    }
    
    .green-gradient {
      background: linear-gradient(135deg, #10b981 0%, #059669 100%);
    }
    
    .card-hover {
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    
    .card-hover:hover {
      transform: translateY(-10px);
      box-shadow: 0 20px 40px rgba(16, 185, 129, 0.2);
    }
    
    .hero-pattern {
      background-image: 
        radial-gradient(circle at 20% 50%, rgba(16, 185, 129, 0.1) 0%, transparent 50%),
        radial-gradient(circle at 80% 80%, rgba(16, 185, 129, 0.1) 0%, transparent 50%);
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full overflow-auto" style="margin: 0; font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;">
  <div class="w-full min-h-full"><!-- Navigation -->
   <nav class="fixed w-full top-0 z-50 backdrop-blur-md" style="background-color: rgba(10, 10, 10, 0.9); border-bottom: 1px solid rgba(16, 185, 129, 0.2);">
    <div class="max-w-7xl mx-auto px-6 py-4">
     <div class="flex justify-between items-center">
      <div class="text-2xl font-bold" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">
       NMZ Web Design
      </div>
      <div class="hidden md:flex gap-8"><a href="#home" class="text-gray-300 hover:text-green-500 transition-colors">Home</a> <a href="#services" class="text-gray-300 hover:text-green-500 transition-colors">Services</a> <a href="#pricing" class="text-gray-300 hover:text-green-500 transition-colors">Pricing</a> <a href="#contact" class="text-gray-300 hover:text-green-500 transition-colors">Contact</a>
      </div><a href="https://wa.me/27641472467" target="_blank" rel="noopener noreferrer" class="px-6 py-2 rounded-full text-white font-semibold transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"> WhatsApp Us </a>
     </div>
    </div>
   </nav><!-- Hero Section -->
   <section id="home" class="gradient-bg hero-pattern pt-32 pb-20 px-6">
    <div class="max-w-7xl mx-auto">
     <div class="grid md:grid-cols-2 gap-12 items-center">
      <div class="fade-in-up">
       <h1 id="hero-headline" class="text-5xl md:text-6xl font-bold mb-6 leading-tight" style="color: #ffffff;">Professional Website Design That Grows Your Business</h1>
       <p id="hero-subtext" class="text-xl mb-8" style="color: #d1d5db;">NMZ Web Design builds fast, beautiful and SEO-ready websites tailored for your brand.</p>
       <div class="flex flex-wrap gap-4"><a href="https://wa.me/27641472467" target="_blank" rel="noopener noreferrer" class="px-8 py-4 rounded-full text-white font-semibold text-lg transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"> WhatsApp Us </a> <a href="#contact" class="px-8 py-4 rounded-full font-semibold text-lg transition-all hover:scale-105" style="background-color: rgba(255, 255, 255, 0.1); color: #ffffff; border: 2px solid #10b981;"> Get a Free Quote </a>
       </div>
      </div>
      <div class="float-animation">
       <svg viewbox="0 0 400 400" class="w-full max-w-md mx-auto"><defs>
         <lineargradient id="grad1" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#10b981;stop-opacity:1" />
          <stop offset="100%" style="stop-color:#059669;stop-opacity:1" />
         </lineargradient>
        </defs> <rect x="50" y="80" width="300" height="220" rx="15" fill="url(#grad1)" opacity="0.2" /> <rect x="70" y="100" width="260" height="180" rx="10" fill="#1a1a1a" stroke="#10b981" stroke-width="2" /> <rect x="85" y="115" width="230" height="30" rx="5" fill="#10b981" opacity="0.3" /> <rect x="85" y="155" width="160" height="15" rx="3" fill="#374151" /> <rect x="85" y="180" width="200" height="15" rx="3" fill="#374151" /> <rect x="85" y="205" width="180" height="15" rx="3" fill="#374151" /> <circle cx="310" cy="260" r="8" fill="#10b981" /> <circle cx="280" cy="260" r="8" fill="#10b981" opacity="0.6" /> <circle cx="250" cy="260" r="8" fill="#10b981" opacity="0.3" />
       </svg>
      </div>
     </div>
    </div>
   </section><!-- About Section -->
   <section id="about" class="py-20 px-6" style="background-color: #0f0f0f;">
    <div class="max-w-4xl mx-auto text-center">
     <h2 class="text-4xl md:text-5xl font-bold mb-6" style="color: #ffffff;">About Us</h2>
     <div class="w-20 h-1 mx-auto mb-8" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"></div>
     <p id="about-text" class="text-lg leading-relaxed" style="color: #d1d5db;">NMZ Web Design is a creative digital studio specialising in custom websites, branding and SEO. We help businesses look professional online and attract real customers. Our mission is to deliver clean designs, strong functionality and results you can see.</p>
    </div>
   </section><!-- Services Section -->
   <section id="services" class="py-20 px-6" style="background-color: #1a1a1a;">
    <div class="max-w-7xl mx-auto">
     <h2 class="text-4xl md:text-5xl font-bold text-center mb-6" style="color: #ffffff;">Our Services</h2>
     <div class="w-20 h-1 mx-auto mb-16" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"></div>
     <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8"><!-- Service Card 1 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M3 3h18v18H3V3zm16 16V5H5v14h14zM7 7h10v2H7V7zm0 4h10v2H7v-2zm0 4h7v2H7v-2z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">Custom Website Design</h3>
       <p style="color: #9ca3af;">Fully tailored websites designed to match your brand identity and business goals with modern aesthetics.</p>
      </div><!-- Service Card 2 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M7 18c-1.1 0-1.99.9-1.99 2S5.9 22 7 22s2-.9 2-2-.9-2-2-2zM1 2v2h2l3.6 7.59-1.35 2.45c-.16.28-.25.61-.25.96 0 1.1.9 2 2 2h12v-2H7.42c-.14 0-.25-.11-.25-.25l.03-.12.9-1.63h7.45c.75 0 1.41-.41 1.75-1.03l3.58-6.49c.08-.14.12-.31.12-.48 0-.55-.45-1-1-1H5.21l-.94-2H1zm16 16c-1.1 0-1.99.9-1.99 2s.89 2 1.99 2 2-.9 2-2-.9-2-2-2z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">E-commerce Websites</h3>
       <p style="color: #9ca3af;">Build powerful online stores with secure payment systems and inventory management for seamless shopping.</p>
      </div><!-- Service Card 3 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M20 6h-4V4c0-1.11-.89-2-2-2h-4c-1.11 0-2 .89-2 2v2H4c-1.11 0-1.99.89-1.99 2L2 19c0 1.11.89 2 2 2h16c1.11 0 2-.89 2-2V8c0-1.11-.89-2-2-2zm-6 0h-4V4h4v2z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">Business Profile Websites</h3>
       <p style="color: #9ca3af;">Professional portfolio sites that showcase your business, services and testimonials to build credibility.</p>
      </div><!-- Service Card 4 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">SEO Setup &amp; Optimization</h3>
       <p style="color: #9ca3af;">Get found on Google with strategic SEO implementation, keyword optimization and technical improvements.</p>
      </div><!-- Service Card 5 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94L14.4 2.81c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">Website Maintenance</h3>
       <p style="color: #9ca3af;">Keep your site running smoothly with regular updates, backups and security monitoring services.</p>
      </div><!-- Service Card 6 -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="w-16 h-16 mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-8 h-8" fill="white" viewbox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
        </svg>
       </div>
       <h3 class="text-2xl font-bold mb-4" style="color: #10b981;">Branding &amp; Logo Design</h3>
       <p style="color: #9ca3af;">Create a memorable brand identity with custom logos, color schemes and visual guidelines.</p>
      </div>
     </div>
    </div>
   </section><!-- Why Choose Us Section -->
   <section class="py-20 px-6" style="background-color: #1a1a1a;">
    <div class="max-w-7xl mx-auto">
     <h2 class="text-4xl md:text-5xl font-bold text-center mb-6" style="color: #ffffff;">Why Choose Us</h2>
     <div class="w-20 h-1 mx-auto mb-16" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"></div>
     <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">Fast Delivery</h3>
       <p style="color: #9ca3af;">Quick turnaround times without compromising quality</p>
      </div>
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M17 1.01L7 1c-1.1 0-2 .9-2 2v18c0 1.1.9 2 2 2h10c1.1 0 2-.9 2-2V3c0-1.1-.9-1.99-2-1.99zM17 19H7V5h10v14z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">Mobile-Friendly</h3>
       <p style="color: #9ca3af;">Fully responsive designs for all devices</p>
      </div>
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1.41 16.09V20h-2.67v-1.93c-1.71-.36-3.16-1.46-3.27-3.4h1.96c.1 1.05.82 1.87 2.65 1.87 1.96 0 2.4-.98 2.4-1.59 0-.83-.44-1.61-2.67-2.14-2.48-.6-4.18-1.62-4.18-3.67 0-1.72 1.39-2.84 3.11-3.21V4h2.67v1.95c1.86.45 2.79 1.86 2.85 3.39H14.3c-.05-1.11-.64-1.87-2.22-1.87-1.5 0-2.4.68-2.4 1.64 0 .84.65 1.39 2.67 1.91s4.18 1.39 4.18 3.91c-.01 1.83-1.38 2.83-3.12 3.16z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">Affordable Packages</h3>
       <p style="color: #9ca3af;">Competitive pricing for all business sizes</p>
      </div>
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">SEO-Ready</h3>
       <p style="color: #9ca3af;">Optimized for search engine visibility</p>
      </div>
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M19 3H5c-1.11 0-2 .9-2 2v14c0 1.1.89 2 2 2h14c1.11 0 2-.9 2-2V5c0-1.1-.89-2-2-2zm-9 14l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">Clean UI/UX</h3>
       <p style="color: #9ca3af;">Modern, intuitive user experiences</p>
      </div>
      <div class="text-center p-6">
       <div class="w-20 h-20 mx-auto mb-6 rounded-full flex items-center justify-center" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
        <svg class="w-10 h-10" fill="white" viewbox="0 0 24 24"><path d="M20 2H4c-1.1 0-1.99.9-1.99 2L2 22l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zM6 9h12v2H6V9zm8 5H6v-2h8v2zm4-6H6V6h12v2z" />
        </svg>
       </div>
       <h3 class="text-xl font-bold mb-3" style="color: #ffffff;">Free Consultation</h3>
       <p style="color: #9ca3af;">Get expert advice at no cost</p>
      </div>
     </div>
    </div>
   </section><!-- Pricing Section -->
   <section id="pricing" class="py-20 px-6" style="background-color: #0f0f0f;">
    <div class="max-w-7xl mx-auto">
     <h2 class="text-4xl md:text-5xl font-bold text-center mb-6" style="color: #ffffff;">Pricing Packages</h2>
     <div class="w-20 h-1 mx-auto mb-4" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"></div>
     <p class="text-center text-xl mb-16" style="color: #9ca3af;">Choose the perfect package for your business needs</p>
     <div class="grid md:grid-cols-3 gap-8"><!-- Starter Package -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #1a1a1a; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="text-center mb-6">
        <h3 class="text-2xl font-bold mb-2" style="color: #10b981;">Starter Website</h3>
        <p class="mb-4" style="color: #9ca3af;">Perfect for personal brands</p>
        <div class="mb-6"><span id="starter-price" class="text-4xl font-bold" style="color: #ffffff;">R1,000 - R3,000</span> <span class="text-lg block mt-1" style="color: #9ca3af;">/once-off</span>
        </div>
       </div>
       <ul class="space-y-4 mb-8">
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Up to 5 pages</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Mobile responsive design</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Basic SEO setup</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Contact form integration</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">1 month support</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Free hosting (1 year)</span></li>
       </ul><a href="#contact" class="block w-full text-center px-6 py-3 rounded-full font-semibold transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;"> Get Started </a>
      </div><!-- Business Package -->
      <div class="card-hover p-8 rounded-2xl relative pulse-animation" style="background: linear-gradient(135deg, rgba(16, 185, 129, 0.1) 0%, rgba(5, 150, 105, 0.1) 100%); border: 2px solid #10b981; transform: scale(1.05);">
       <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 px-4 py-1 rounded-full text-sm font-bold" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;">
        MOST POPULAR
       </div>
       <div class="text-center mb-6">
        <h3 class="text-2xl font-bold mb-2" style="color: #10b981;">Business Website</h3>
        <p class="mb-4" style="color: #9ca3af;">Ideal for growing businesses</p>
        <div class="mb-6"><span id="business-price" class="text-5xl font-bold" style="color: #ffffff;">R3,500 - R8,000</span> <span class="text-lg block mt-1" style="color: #9ca3af;">/once-off</span>
        </div>
       </div>
       <ul class="space-y-4 mb-8">
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Up to 10 pages</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Advanced SEO optimization</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Blog integration</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Social media integration</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Google Analytics setup</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">3 months support</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Free hosting (1 year)</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Custom email setup</span></li>
       </ul><a href="#contact" class="block w-full text-center px-6 py-3 rounded-full font-semibold transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;"> Get Started </a>
      </div><!-- E-commerce Package -->
      <div class="card-hover p-8 rounded-2xl" style="background-color: #1a1a1a; border: 1px solid rgba(16, 185, 129, 0.2);">
       <div class="text-center mb-6">
        <h3 class="text-2xl font-bold mb-2" style="color: #10b981;">E-commerce Website</h3>
        <p class="mb-4" style="color: #9ca3af;">Full online store solution</p>
        <div class="mb-6"><span id="ecommerce-price" class="text-4xl font-bold" style="color: #ffffff;">R8,500 - R15,000</span> <span class="text-lg block mt-1" style="color: #9ca3af;">/once-off</span>
        </div>
       </div>
       <ul class="space-y-4 mb-8">
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Unlimited products</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Payment gateway integration</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Inventory management</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Customer account system</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Order tracking &amp; management</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Product reviews system</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">6 months support</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">Free hosting (1 year)</span></li>
        <li class="flex items-start gap-3">
         <svg class="w-6 h-6 flex-shrink-0" fill="#10b981" viewbox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg><span style="color: #d1d5db;">SSL certificate included</span></li>
       </ul><a href="#contact" class="block w-full text-center px-6 py-3 rounded-full font-semibold transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;"> Get Started </a>
      </div>
     </div>
     <div class="mt-16 text-center p-8 rounded-2xl" style="background-color: #1a1a1a; border: 1px solid rgba(16, 185, 129, 0.2);">
      <h3 class="text-2xl font-bold mb-4" style="color: #ffffff;">Custom Solutions Available</h3>
      <p class="text-lg mb-6" style="color: #9ca3af;">Need something more specific? We offer custom packages tailored to your unique requirements.</p><a href="#contact" class="inline-block px-8 py-4 rounded-full font-semibold text-lg transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;"> Request Custom Quote </a>
     </div>
    </div>
   </section><!-- Contact Section -->
   <section id="contact" class="py-20 px-6" style="background-color: #1a1a1a;">
    <div class="max-w-5xl mx-auto">
     <h2 class="text-4xl md:text-5xl font-bold text-center mb-6" style="color: #ffffff;">Get In Touch</h2>
     <div class="w-20 h-1 mx-auto mb-16" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"></div>
     <div class="grid md:grid-cols-2 gap-12"><!-- Contact Form -->
      <div>
       <form id="contact-form" class="space-y-6">
        <div><label for="name" class="block mb-2 font-semibold" style="color: #ffffff;">Name</label> <input type="text" id="name" name="name" required class="w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500" style="background-color: #0f0f0f; color: #ffffff; border: 1px solid rgba(16, 185, 129, 0.2);">
        </div>
        <div><label for="email" class="block mb-2 font-semibold" style="color: #ffffff;">Email</label> <input type="email" id="email" name="email" required class="w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500" style="background-color: #0f0f0f; color: #ffffff; border: 1px solid rgba(16, 185, 129, 0.2);">
        </div>
        <div><label for="phone" class="block mb-2 font-semibold" style="color: #ffffff;">Phone</label> <input type="tel" id="phone" name="phone" class="w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500" style="background-color: #0f0f0f; color: #ffffff; border: 1px solid rgba(16, 185, 129, 0.2);">
        </div>
        <div><label for="message" class="block mb-2 font-semibold" style="color: #ffffff;">Message</label> <textarea id="message" name="message" rows="4" required class="w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500" style="background-color: #0f0f0f; color: #ffffff; border: 1px solid rgba(16, 185, 129, 0.2);"></textarea>
        </div><button type="submit" class="w-full px-8 py-4 rounded-full font-semibold text-lg transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;"> Send Message </button>
        <div id="form-message" class="hidden p-4 rounded-lg text-center font-semibold"></div>
       </form>
      </div><!-- Contact Info -->
      <div class="space-y-8">
       <div class="p-6 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
        <div class="flex items-start gap-4">
         <div class="w-12 h-12 rounded-full flex items-center justify-center flex-shrink-0" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
          <svg class="w-6 h-6" fill="white" viewbox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z" />
          </svg>
         </div>
         <div>
          <h3 class="font-bold mb-2" style="color: #ffffff;">Phone</h3>
          <p id="phone-display" style="color: #9ca3af;">064 147 2467</p>
         </div>
        </div>
       </div>
       <div class="p-6 rounded-2xl" style="background-color: #0f0f0f; border: 1px solid rgba(16, 185, 129, 0.2);">
        <div class="flex items-start gap-4">
         <div class="w-12 h-12 rounded-full flex items-center justify-center flex-shrink-0" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
          <svg class="w-6 h-6" fill="white" viewbox="0 0 24 24"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z" />
          </svg>
         </div>
         <div>
          <h3 class="font-bold mb-2" style="color: #ffffff;">Email</h3>
          <p id="email-display" style="color: #9ca3af;">nmz.web.design@gmail.com</p>
         </div>
        </div>
       </div><a href="https://wa.me/27641472467" target="_blank" rel="noopener noreferrer" class="block p-6 rounded-2xl text-center font-bold text-lg transition-all hover:scale-105" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); color: #ffffff;">
        <div class="flex items-center justify-center gap-3">
         <svg class="w-6 h-6" fill="white" viewbox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z" />
         </svg> Chat on WhatsApp
        </div></a>
      </div>
     </div>
    </div>
   </section><!-- Footer -->
   <footer class="py-12 px-6" style="background-color: #0a0a0a; border-top: 1px solid rgba(16, 185, 129, 0.2);">
    <div class="max-w-7xl mx-auto">
     <div class="grid md:grid-cols-4 gap-8 mb-8">
      <div>
       <div class="text-2xl font-bold mb-4" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">
        NMZ Web Design
       </div>
       <p style="color: #9ca3af;">Building professional websites that grow your business.</p>
      </div>
      <div>
       <h3 class="font-bold mb-4" style="color: #ffffff;">Quick Links</h3>
       <ul class="space-y-2">
        <li><a href="#home" class="text-gray-400 hover:text-green-500 transition-colors">Home</a></li>
        <li><a href="#services" class="text-gray-400 hover:text-green-500 transition-colors">Services</a></li>
        <li><a href="#pricing" class="text-gray-400 hover:text-green-500 transition-colors">Pricing</a></li>
        <li><a href="#contact" class="text-gray-400 hover:text-green-500 transition-colors">Contact</a></li>
       </ul>
      </div>
      <div>
       <h3 class="font-bold mb-4" style="color: #ffffff;">Services</h3>
       <ul class="space-y-2">
        <li><span class="text-gray-400">Website Design</span></li>
        <li><span class="text-gray-400">E-commerce</span></li>
        <li><span class="text-gray-400">SEO</span></li>
        <li><span class="text-gray-400">Branding</span></li>
       </ul>
      </div>
      <div>
       <h3 class="font-bold mb-4" style="color: #ffffff;">Follow Us</h3>
       <div class="flex gap-4"><a href="#" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-full flex items-center justify-center transition-all hover:scale-110" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
         <svg class="w-5 h-5" fill="white" viewbox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z" />
         </svg></a> <a href="#" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-full flex items-center justify-center transition-all hover:scale-110" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
         <svg class="w-5 h-5" fill="white" viewbox="0 0 24 24"><path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z" />
         </svg></a> <a href="#" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-full flex items-center justify-center transition-all hover:scale-110" style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);">
         <svg class="w-5 h-5" fill="white" viewbox="0 0 24 24"><path d="M12 0C8.74 0 8.333.015 7.053.072 5.775.132 4.905.333 4.14.63c-.789.306-1.459.717-2.126 1.384S.935 3.35.63 4.14C.333 4.905.131 5.775.072 7.053.012 8.333 0 8.74 0 12s.015 3.667.072 4.947c.06 1.277.261 2.148.558 2.913.306.788.717 1.459 1.384 2.126.667.666 1.336 1.079 2.126 1.384.766.296 1.636.499 2.913.558C8.333 23.988 8.74 24 12 24s3.667-.015 4.947-.072c1.277-.06 2.148-.262 2.913-.558.788-.306 1.459-.718 2.126-1.384.666-.667 1.079-1.335 1.384-2.126.296-.765.499-1.636.558-2.913.06-1.28.072-1.687.072-4.947s-.015-3.667-.072-4.947c-.06-1.277-.262-2.149-.558-2.913-.306-.789-.718-1.459-1.384-2.126C21.319 1.347 20.651.935 19.86.63c-.765-.297-1.636-.499-2.913-.558C15.667.012 15.26 0 12 0zm0 2.16c3.203 0 3.585.016 4.85.071 1.17.055 1.805.249 2.227.415.562.217.96.477 1.382.896.419.42.679.819.896 1.381.164.422.36 1.057.413 2.227.057 1.266.07 1.646.07 4.85s-.015 3.585-.074 4.85c-.061 1.17-.256 1.805-.421 2.227-.224.562-.479.96-.899 1.382-.419.419-.824.679-1.38.896-.42.164-1.065.36-2.235.413-1.274.057-1.649.07-4.859.07-3.211 0-3.586-.015-4.859-.074-1.171-.061-1.816-.256-2.236-.421-.569-.224-.96-.479-1.379-.899-.421-.419-.69-.824-.9-1.38-.165-.42-.359-1.065-.42-2.235-.045-1.26-.061-1.649-.061-4.844 0-3.196.016-3.586.061-4.861.061-1.17.255-1.814.42-2.234.21-.57.479-.96.9-1.381.419-.419.81-.689 1.379-.898.42-.166 1.051-.361 2.221-.421 1.275-.045 1.65-.06 4.859-.06l.045.03zm0 3.678c-3.405 0-6.162 2.76-6.162 6.162 0 3.405 2.76 6.162 6.162 6.162 3.405 0 6.162-2.76 6.162-6.162 0-3.405-2.76-6.162-6.162-6.162zM12 16c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zm7.846-10.405c0 .795-.646 1.44-1.44 1.44-.795 0-1.44-.646-1.44-1.44 0-.794.646-1.439 1.44-1.439.793-.001 1.44.645 1.44 1.439z" />
         </svg></a>
       </div>
      </div>
     </div>
     <div class="pt-8 text-center" style="border-top: 1px solid rgba(16, 185, 129, 0.2);">
      <p id="copyright" style="color: #9ca3af;">© 2025 NMZ Web Design — All Rights Reserved</p>
     </div>
    </div>
   </footer>
  </div>
  <script>
    const defaultConfig = {
      background_color: "#0a0a0a",
      surface_color: "#1a1a1a",
      text_color: "#ffffff",
      primary_action: "#10b981",
      secondary_action: "#059669",
      hero_headline: "Professional Website Design That Grows Your Business",
      hero_subtext: "NMZ Web Design builds fast, beautiful and SEO-ready websites tailored for your brand.",
      about_text: "NMZ Web Design is a creative digital studio specialising in custom websites, branding and SEO. We help businesses look professional online and attract real customers. Our mission is to deliver clean designs, strong functionality and results you can see.",
      starter_price: "R1,000 - R3,000",
      business_price: "R3,500 - R8,000",
      ecommerce_price: "R8,500 - R15,000",
      phone_number: "064 147 2467",
      email_address: "nmz.web.design@gmail.com",
      copyright_text: "© 2025 NMZ Web Design — All Rights Reserved",
      font_family: "Inter",
      font_size: 16
    };

    async function onConfigChange(config) {
      const customFont = config.font_family || defaultConfig.font_family;
      const baseFontStack = '-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif';
      const baseSize = config.font_size || defaultConfig.font_size;

      document.body.style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.body.style.fontSize = `${baseSize}px`;

      const backgroundColor = config.background_color || defaultConfig.background_color;
      const surfaceColor = config.surface_color || defaultConfig.surface_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const primaryAction = config.primary_action || defaultConfig.primary_action;
      const secondaryAction = config.secondary_action || defaultConfig.secondary_action;

      document.querySelectorAll('.gradient-bg').forEach(el => {
        el.style.background = `linear-gradient(135deg, ${backgroundColor} 0%, ${surfaceColor} 100%)`;
      });

      document.querySelectorAll('section').forEach(el => {
        if (el.style.backgroundColor === 'rgb(15, 15, 15)' || el.style.backgroundColor === '#0f0f0f') {
          el.style.backgroundColor = backgroundColor;
        } else if (el.style.backgroundColor === 'rgb(26, 26, 26)' || el.style.backgroundColor === '#1a1a1a') {
          el.style.backgroundColor = surfaceColor;
        }
      });

      document.querySelectorAll('h1, h2, h3, h4, h5, h6').forEach(el => {
        if (!el.style.color || el.style.color === 'rgb(255, 255, 255)' || el.style.color === '#ffffff' || el.style.color === `rgb(16, 185, 129)`) {
          el.style.color = textColor;
        }
      });

      document.querySelectorAll('.green-gradient, [style*="background: linear-gradient(135deg, #10b981"]').forEach(el => {
        el.style.background = `linear-gradient(135deg, ${primaryAction} 0%, ${secondaryAction} 100%)`;
      });

      const heroHeadline = document.getElementById('hero-headline');
      if (heroHeadline) {
        heroHeadline.textContent = config.hero_headline || defaultConfig.hero_headline;
        heroHeadline.style.fontSize = `${baseSize * 3}px`;
      }

      const heroSubtext = document.getElementById('hero-subtext');
      if (heroSubtext) {
        heroSubtext.textContent = config.hero_subtext || defaultConfig.hero_subtext;
        heroSubtext.style.fontSize = `${baseSize * 1.25}px`;
      }

      const aboutText = document.getElementById('about-text');
      if (aboutText) {
        aboutText.textContent = config.about_text || defaultConfig.about_text;
        aboutText.style.fontSize = `${baseSize * 1.125}px`;
      }

      const starterPrice = document.getElementById('starter-price');
      if (starterPrice) {
        starterPrice.textContent = config.starter_price || defaultConfig.starter_price;
      }

      const businessPrice = document.getElementById('business-price');
      if (businessPrice) {
        businessPrice.textContent = config.business_price || defaultConfig.business_price;
      }

      const ecommercePrice = document.getElementById('ecommerce-price');
      if (ecommercePrice) {
        ecommercePrice.textContent = config.ecommerce_price || defaultConfig.ecommerce_price;
      }

      const phoneDisplay = document.getElementById('phone-display');
      if (phoneDisplay) {
        phoneDisplay.textContent = config.phone_number || defaultConfig.phone_number;
      }

      const emailDisplay = document.getElementById('email-display');
      if (emailDisplay) {
        emailDisplay.textContent = config.email_address || defaultConfig.email_address;
      }

      const copyright = document.getElementById('copyright');
      if (copyright) {
        copyright.textContent = config.copyright_text || defaultConfig.copyright_text;
        copyright.style.fontSize = `${baseSize * 0.875}px`;
      }
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ background_color: value });
              }
            }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ surface_color: value });
              }
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ text_color: value });
              }
            }
          },
          {
            get: () => config.primary_action || defaultConfig.primary_action,
            set: (value) => {
              config.primary_action = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ primary_action: value });
              }
            }
          },
          {
            get: () => config.secondary_action || defaultConfig.secondary_action,
            set: (value) => {
              config.secondary_action = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ secondary_action: value });
              }
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            if (window.elementSdk) {
              window.elementSdk.setConfig({ font_family: value });
            }
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            if (window.elementSdk) {
              window.elementSdk.setConfig({ font_size: value });
            }
          }
        }
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ["hero_headline", config.hero_headline || defaultConfig.hero_headline],
        ["hero_subtext", config.hero_subtext || defaultConfig.hero_subtext],
        ["about_text", config.about_text || defaultConfig.about_text],
        ["starter_price", config.starter_price || defaultConfig.starter_price],
        ["business_price", config.business_price || defaultConfig.business_price],
        ["ecommerce_price", config.ecommerce_price || defaultConfig.ecommerce_price],
        ["phone_number", config.phone_number || defaultConfig.phone_number],
        ["email_address", config.email_address || defaultConfig.email_address],
        ["copyright_text", config.copyright_text || defaultConfig.copyright_text]
      ]);
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }

    document.getElementById('contact-form').addEventListener('submit', function(e) {
      e.preventDefault();
      
      const formMessage = document.getElementById('form-message');
      formMessage.textContent = 'Thank you! Your message has been sent. We\'ll get back to you soon.';
      formMessage.style.backgroundColor = '#10b981';
      formMessage.style.color = '#ffffff';
      formMessage.classList.remove('hidden');
      
      this.reset();
      
      setTimeout(() => {
        formMessage.classList.add('hidden');
      }, 5000);
    });

    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          target.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
          });
        }
      });
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9ac37ee0370ec13d',t:'MTc2NTQ0MDUyMi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
