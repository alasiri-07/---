
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة الخرائط البحثية المتقدمة</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#1E40AF',
                        secondary: '#3B82F6',
                        success: '#10B981',
                        warning: '#F59E0B',
                        danger: '#EF4444',
                        dark: '#1F2937'
                    }
                }
            }
        }
    </script>

    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <!-- Leaflet.draw CSS -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet.draw/1.0.4/leaflet.draw.css" />

    <!-- Leaflet.markercluster CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet.markercluster@1.5.3/dist/MarkerCluster.css" />
    <link rel="stylesheet" href="https://unpkg.com/leaflet.markercluster@1.5.3/dist/MarkerCluster.Default.css" />
    
    <!-- Leaflet Fullscreen CSS -->
    <link rel="stylesheet" href="https://api.mapbox.com/mapbox.js/plugins/leaflet-fullscreen/v1.0.1/leaflet.fullscreen.css" />
    
    <!-- Leaflet Routing Machine CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet-routing-machine@3.2.12/dist/leaflet-routing-machine.css" />
    
    <!-- Leaflet Control Geocoder CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet-control-geocoder/dist/Control.Geocoder.css" />

    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

    <!-- Custom Google Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --sidebar-width: 400px;
        }
        
        body {
            font-family: 'Cairo', sans-serif;
            background: linear-gradient(135deg, #f0f9ff 0%, #e6f7ff 100%);
            transition: background 0.5s;
        }
        
        .dark-mode {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: #e2e8f0;
        }
        
        .marker-cluster-small, .marker-cluster-medium, .marker-cluster-large {
            background-color: rgba(26, 62, 114, 0.6);
        }
        .marker-cluster-small div, .marker-cluster-medium div, .marker-cluster-large div {
            background-color: rgba(13, 43, 86, 0.8);
        }
        .leaflet-popup-content-wrapper { 
            border-radius: 12px; 
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        .leaflet-popup-content { 
            font-size: 14px; 
            line-height: 1.6;
            max-width: 280px;
        }
        
        /* Custom Kilometer Marker Style */
        .kilometer-marker-icon {
            background-color: #D32F2F; /* Red color */
            border: 2px solid #FFFFFF;
            color: #FFFFFF;
            font-weight: bold;
            text-align: center;
            border-radius: 4px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.5);
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Scrollbar styles */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #888; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #555; }

        /* Custom marker for search coordinates */
        .search-marker-icon {
            background-color: #10B981; /* Green color */
            border: 2px solid #FFFFFF;
            color: #FFFFFF;
            font-weight: bold;
            text-align: center;
            border-radius: 50%;
            width: 36px;
            height: 36px;
            line-height: 32px; /* Center icon vertically */
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 18px;
        }

        /* Custom draw marker icon */
        .drawn-marker-icon {
            background-color: #FDFEFE;
            border: 2px solid #1F2937;
            color: #1F2937; /* Dark gray for contrast */
            text-align: center;
            border-radius: 50%;
            width: 38px;
            height: 38px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 20px;
        }
        /* Style for drawn marker icon with an image */
        .drawn-marker-icon.has-image {
            background-color: transparent;
            border: 2px solid #FFFFFF;
            padding: 2px;
        }
        .drawn-marker-icon img {
            border-radius: 50%;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        /* Style for drawn marker icon with an emoji */
        .drawn-marker-icon.has-emoji {
            background-color: rgba(255, 255, 255, 0.9);
            border: 2px solid #9CA3AF;
        }

        /* Styling for the live measurement tooltip */
        .leaflet-tooltip.leaflet-tooltip-bottom.live-measure-tooltip {
            background-color: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 6px 12px;
            border-radius: 6px;
            font-size: 13px;
            white-space: nowrap;
            opacity: 1;
            box-shadow: 0 2px 6px rgba(0,0,0,0.4);
            pointer-events: none; /* Allows clicks to pass through to the map */
        }
        .popup-edit-button {
            margin-top: 12px;
            padding: 6px 12px;
            background: linear-gradient(to right, #3b82f6, #2563eb);
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 13px;
            font-weight: bold;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }
        .popup-edit-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(59, 130, 246, 0.4);
        }
        
        /* Drag and drop area */
        .drop-area {
            border: 2px dashed #3B82F6;
            border-radius: 10px;
            padding: 25px;
            text-align: center;
            background: rgba(59, 130, 246, 0.05);
            transition: all 0.3s;
            cursor: pointer;
            margin-bottom: 15px;
        }
        .drop-area.active {
            background: rgba(59, 130, 246, 0.15);
            border-color: #2563eb;
        }
        .drop-area i {
            font-size: 48px;
            color: #3B82F6;
            margin-bottom: 15px;
        }
        
        /* Category icon in sidebar */
        .category-icon {
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            flex-shrink: 0;
        }
        .file-icon {
            width: 20px;
            height: 20px;
            border-radius: 4px;
            object-fit: cover;
            flex-shrink: 0;
        }
        
        /* File list styling */
        .file-item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 8px 12px;
            border-radius: 8px;
            transition: all 0.2s;
            position: relative;
        }
        .file-item:hover {
            background-color: #f3f4f6;
        }
        
        /* Custom marker popup */
        .custom-popup {
            min-width: 250px;
            padding: 15px;
        }
        .custom-popup h4 {
            font-size: 18px;
            margin-bottom: 10px;
            color: #1E40AF;
            font-weight: 700;
            border-bottom: 2px solid #f0f0f0;
            padding-bottom: 8px;
        }
        .custom-popup p {
            font-size: 14px;
            line-height: 1.6;
            color: #4b5563;
        }
        .custom-popup .popup-icon {
            font-size: 24px;
            text-align: center;
            margin-bottom: 10px;
            color: #3B82F6;
        }
        .custom-popup .popup-image {
            width: 100%;
            border-radius: 8px;
            margin-bottom: 10px;
            max-height: 150px;
            object-fit: cover;
        }
        
        /* Badge styling */
        .file-count-badge {
            background-color: #e5e7eb;
            color: #4b5563;
            font-size: 12px;
            font-weight: 600;
            border-radius: 9999px;
            padding: 2px 8px;
            min-width: 28px;
            text-align: center;
        }
        
        /* Add category button */
        .add-category-btn {
            background: linear-gradient(to right, #10B981, #059669);
            color: white;
            border-radius: 8px;
            padding: 10px 15px;
            font-weight: 600;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            margin-top: 15px;
            transition: all 0.3s;
        }
        .add-category-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(16, 185, 129, 0.3);
        }
        
        /* Mobile Header */
        .mobile-header {
            display: none;
            padding: 10px 15px;
            background: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            z-index: 1000;
        }
        
        /* Sidebar for mobile */
        @media (max-width: 1024px) {
            #sidebar {
                position: fixed;
                top: 0;
                right: -100%;
                height: 100vh; 
                width: 100% !important; /* Override inline style for mobile */
                z-index: 1100;
                transition: right 0.3s ease;
                border-radius: 0;
                box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            }
            
            #sidebar.active {
                right: 0;
            }
            
            .mobile-header {
                display: flex;
                justify-content: space-between;
                align-items: center;
            }
            
            #app {
                flex-direction: column;
            }
            
            #map {
                height: calc(100vh - 60px);
            }
            
            .overlay {
                display: none;
                position: fixed;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;
                background: rgba(0,0,0,0.5);
                z-index: 1000;
            }
            
            #sidebar.active ~ .overlay {
                display: block;
            }
            
            .tools-bar {
                flex-wrap: wrap;
                gap: 8px;
                padding: 8px;
            }
            
            .tools-bar button {
                padding: 8px 12px;
                font-size: 12px;
            }
            
            .tools-dropdown {
                position: relative;
            }
            
            .tools-dropdown-content {
                position: absolute;
                top: 100%;
                right: 0;
                background: white;
                border-radius: 8px;
                box-shadow: 0 4px 12px rgba(0,0,0,0.15);
                z-index: 100;
                min-width: 200px;
                padding: 10px;
            }

            #resizer {
                display: none; /* Hide resizer on mobile */
            }
        }

        #fab-menu {
            position: absolute;
            bottom: 90px;
            right: 24px;
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 12px;
        }

        .fab-menu-item {
            display: flex;
            align-items: center;
            gap: 10px;
            background-color: white;
            padding: 8px 16px;
            border-radius: 30px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: all 0.3s ease;
            transform: scale(0);
            transform-origin: bottom right;
        }
        
        #mobile-fab.active + #fab-menu .fab-menu-item {
            transform: scale(1);
        }

        #mobile-fab.active + #fab-menu .fab-menu-item:nth-child(1) { transition-delay: 0.2s; }
        #mobile-fab.active + #fab-menu .fab-menu-item:nth-child(2) { transition-delay: 0.1s; }
        #mobile-fab.active + #fab-menu .fab-menu-item:nth-child(3) { transition-delay: 0s; }

        .fab-menu-item .fab-icon {
            width: 20px;
            text-align: center;
        }
        
        /* 3D Effects */
        .card {
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
        }
        
        /* Dark mode toggle */
        .toggle-container {
            position: relative;
            width: 60px;
            height: 30px;
            background: #e2e8f0;
            border-radius: 15px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .toggle-container.dark {
            background: #334155;
        }
        
        .toggle-btn {
            position: absolute;
            top: 3px;
            left: 3px;
            width: 24px;
            height: 24px;
            background: white;
            border-radius: 50%;
            transition: all 0.3s ease;
        }
        
        .toggle-container.dark .toggle-btn {
            transform: translateX(30px);
            background: #0f172a;
        }
        
        /* Animation */
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        /* Modern sidebar */
        #categories-nav {
            scrollbar-width: thin;
        }
        
        .category-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 16px;
            background: rgba(30, 64, 175, 0.05);
            border-radius: 8px;
            margin-bottom: 10px;
            cursor: pointer;
        }
        
        .category-header:hover {
            background: rgba(30, 64, 175, 0.1);
        }
        
        .file-list-container {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease;
        }
        
        .file-list-container.expanded {
            max-height: 500px;
        }
        
        /* Smart search bar */
        .smart-search {
            position: relative;
            margin-bottom: 15px;
        }
        
        .smart-search input {
            width: 100%;
            padding: 12px 45px 12px 15px;
            border-radius: 30px;
            border: 1px solid #ddd;
            background: rgba(255,255,255,0.9);
            font-size: 14px;
        }
        
        .smart-search i {
            position: absolute;
            top: 50%;
            left: 15px;
            transform: translateY(-50%);
            color: #9CA3AF;
        }
        
        /* Modern buttons */
        .modern-btn {
            border-radius: 30px;
            padding: 10px 20px;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .modern-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 14px rgba(0,0,0,0.15);
        }
        
        .modern-btn-primary {
            background: linear-gradient(to right, #3b82f6, #2563eb);
            color: white;
        }
        
        .modern-btn-success {
            background: linear-gradient(to right, #10b981, #059669);
            color: white;
        }
        
        .modern-btn-warning {
            background: linear-gradient(to right, #f59e0b, #d97706);
            color: white;
        }
        
        .modern-btn-danger {
            background: linear-gradient(to right, #ef4444, #dc2626);
            color: white;
        }
    </style>
</head>
<body class="bg-gray-50">

    <!-- Mobile Header -->
    <div class="mobile-header lg:hidden">
        <button id="mobile-menu-toggle" class="text-primary text-xl">
            <i class="fas fa-bars"></i>
        </button>
        <h1 class="text-xl font-bold text-primary">
            <i class="fas fa-globe-africa mr-2"></i>
            الخرائط المتقدمة
        </h1>
        <div class="flex items-center gap-3">
            <div id="dark-mode-toggle" class="toggle-container">
                <div class="toggle-btn"></div>
            </div>
            <button id="mobile-search-toggle" class="text-primary text-xl">
                <i class="fas fa-search"></i>
            </button>
        </div>
    </div>
    
    <!-- Overlay for mobile sidebar -->
    <div class="overlay"></div>

    <div id="app" class="flex h-screen w-screen overflow-hidden">
        <!-- Sidebar -->
        <aside id="sidebar" class="bg-white shadow-xl flex flex-col transition-all duration-300 border-l border-gray-200 flex-shrink-0" style="width: var(--sidebar-width);">
            <header class="p-5 border-b bg-gradient-to-r from-primary to-secondary">
                <div class="flex items-center justify-between">
                    <h1 class="text-xl font-bold text-white flex items-center gap-3">
                        <i class="fas fa-globe-africa"></i>
                        الخرائط المتقدمة
                    </h1>
                    <button id="sidebar-toggle" class="text-white lg:hidden">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
            </header>
            
            <div class="p-4 border-b space-y-3 bg-white overflow-y-auto">
                <!-- Smart Search -->
                <div class="smart-search">
                    <i class="fas fa-search text-gray-400"></i>
                    <input type="text" id="smart-search-input" placeholder="ابحث عن مواقع، إحداثيات، فئات...">
                </div>
                
                <div id="drop-area" class="drop-area card">
                    <i class="fas fa-cloud-upload-alt"></i>
                    <h3 class="font-bold text-lg text-primary mb-2">سحب وإفلات الملفات</h3>
                    <p class="text-gray-600 mb-3">اسحب ملفات KMZ/KML هنا أو انقر لاختيار الملفات</p>
                    <label for="kmz-file" class="cursor-pointer modern-btn modern-btn-primary">
                        <i class="fas fa-upload"></i>
                        <span>اختر ملفات</span>
                        <input type="file" id="kmz-file" class="hidden" accept=".kmz,.kml" multiple>
                    </label>
                </div>

                <div class="text-sm text-gray-700">
                    <label for="icon-size-slider" class="block mb-2 font-semibold flex items-center gap-2">
                        <i class="fas fa-arrows-alt"></i>
                        <span>حجم الأيقونات: <span id="icon-size-value">32</span>px</span>
                    </label>
                    <input type="range" id="icon-size-slider" min="16" max="64" value="32" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer">
                </div>

                <!-- Coordinate Search Section -->
                <div class="border-t pt-4 mt-4">
                    <h3 class="font-semibold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-map-marker-alt text-warning"></i>
                        البحث بالإحداثيات
                    </h3>
                    <div class="flex flex-col gap-3">
                        <div class="flex items-center gap-2">
                            <i class="fas fa-latitude text-gray-500"></i>
                            <input type="text" id="latitude-input" placeholder="خط العرض (مثال: 24.46)" class="p-2 border rounded-md w-full text-sm">
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fas fa-longitude text-gray-500"></i>
                            <input type="text" id="longitude-input" placeholder="خط الطول (مثال: 39.6)" class="p-2 border rounded-md w-full text-sm">
                        </div>
                        <button id="search-coords-btn" class="w-full modern-btn modern-btn-warning">
                            <i class="fas fa-search-location"></i>
                            <span>بحث بالإحداثيات</span>
                        </button>
                    </div>
                </div>

                <!-- Address Search Section -->
                <div class="border-t pt-4 mt-4">
                    <h3 class="font-semibold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-location-dot text-success"></i>
                        البحث بالعنوان
                    </h3>
                    <div class="flex flex-col gap-3">
                        <div class="flex items-center gap-2">
                            <i class="fas fa-map text-gray-500"></i>
                            <input type="text" id="address-input" placeholder="عنوان أو مكان (مثال: مكة المكرمة)" class="p-2 border rounded-md w-full text-sm">
                        </div>
                        <button id="search-address-btn" class="w-full modern-btn modern-btn-success">
                            <i class="fas fa-map-marker-alt"></i>
                            <span>بحث بالعنوان</span>
                        </button>
                    </div>
                </div>
            </div>

            <nav id="categories-nav" class="flex-grow overflow-y-auto p-3 space-y-3 bg-gray-50">
                <h3 class="font-bold text-gray-800 flex items-center gap-2 mb-3">
                    <i class="fas fa-layer-group text-primary"></i>
                    فئات الخريطة
                </h3>
                <!-- Categories will be rendered here by JavaScript -->
            </nav>

            <div class="p-3 border-t bg-white">
                <button id="add-category-btn" class="add-category-btn">
                    <i class="fas fa-plus"></i>
                    <span>إضافة فئة جديدة</span>
                </button>
            </div>

            <footer class="p-4 border-t bg-gray-50">
                <button id="clear-all-btn" class="w-full modern-btn modern-btn-danger">
                    <i class="fas fa-trash-alt"></i>
                    <span>مسح كل البيانات</span>
                </button>
            </footer>
        </aside>

        <!-- Resizer Handle -->
        <div id="resizer" class="w-2 cursor-col-resize bg-gray-200 hover:bg-primary transition-colors z-20 flex-shrink-0"></div>

        <!-- Main Content -->
        <main class="flex-grow flex flex-col relative">
            <!-- New Tools Bar at the top -->
            <div class="flex-shrink-0 p-3 bg-white shadow-md z-10 flex-wrap items-center justify-center gap-4 tools-bar hidden lg:flex">
                <!-- Measurement Tools Dropdown -->
                <div class="tools-dropdown">
                    <button id="measure-tool-dropdown-btn" type="button" class="inline-flex items-center rounded-full border border-gray-300 shadow-sm px-4 py-2 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">
                        <i class="fas fa-ruler-combined mr-2 text-primary"></i> أدوات القياس <i class="fas fa-chevron-down ml-2 -mr-1"></i>
                    </button>
                    <div id="measure-tool-dropdown-menu" class="tools-dropdown-content hidden">
                        <div class="py-1" role="menu" aria-orientation="vertical" aria-labelledby="measure-tool-dropdown-btn">
                            <button id="measure-polyline-btn" class="block w-full text-right px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900 flex items-center gap-2 justify-end">
                                <i class="fas fa-road mr-2 text-secondary"></i> قياس خط (مسافة)
                            </button>
                            <button id="measure-polygon-btn" class="block w-full text-right px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900 flex items-center gap-2 justify-end">
                                <i class="fas fa-draw-polygon mr-2 text-success"></i> قياس مضلع (مساحة)
                            </button>
                             <button id="measure-circle-btn" class="block w-full text-right px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900 flex items-center gap-2 justify-end">
                                <i class="fas fa-circle mr-2 text-warning"></i> قياس دائرة (نصف قطر ومساحة)
                            </button>
                        </div>
                    </div>
                </div>

                <button id="add-custom-marker-btn" class="inline-flex items-center rounded-full border border-gray-300 shadow-sm px-4 py-2 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">
                    <i class="fas fa-map-marker-alt mr-2 text-danger"></i> إضافة علامة موضعية
                </button>
                <button id="export-drawings-btn" class="inline-flex items-center rounded-full border border-gray-300 shadow-sm px-4 py-2 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">
                    <i class="fas fa-download mr-2 text-primary"></i> تصدير الرسوم
                </button>
                <button id="clear-drawings-btn" class="inline-flex items-center rounded-full border border-red-300 shadow-sm px-4 py-2 bg-red-100 text-sm font-medium text-red-700 hover:bg-red-200 focus:outline-none">
                    <i class="fas fa-eraser mr-2"></i> مسح الرسوم
                </button>
                <button id="fullscreen-toggle-btn" class="inline-flex items-center rounded-full border border-gray-300 shadow-sm px-4 py-2 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">
                    <i class="fas fa-expand mr-2 text-dark"></i> ملء الشاشة
                </button>
                
                <!-- New Tools -->
                <button id="satellite-toggle-btn" class="inline-flex items-center rounded-full border border-gray-300 shadow-sm px-4 py-2 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">
                    <i class="fas fa-satellite mr-2 text-green-600"></i> صور الأقمار
                </button>
            </div>
            
            <div id="map" class="flex-grow z-0"></div>
            
            <div class="absolute bottom-4 right-4 z-10 bg-white p-3 rounded-lg shadow-lg flex items-center gap-3 card">
                <div class="w-3 h-3 rounded-full bg-success animate-pulse"></div>
                <span id="coordinates-display" class="text-sm text-gray-700">24.4667, 39.6000</span>
            </div>
            
            <div class="lg:hidden">
                <button id="mobile-fab" class="fixed bottom-6 right-6 z-[1001] w-14 h-14 rounded-full bg-primary text-white shadow-lg flex items-center justify-center transition-transform duration-300">
                    <i class="fas fa-plus text-xl"></i>
                </button>
                <div id="fab-menu">
                     <div id="fab-measure-polygon" class="fab-menu-item">
                        <span class="font-semibold text-sm">قياس مساحة</span>
                        <i class="fas fa-draw-polygon text-success fab-icon"></i>
                    </div>
                     <div id="fab-measure-polyline" class="fab-menu-item">
                        <span class="font-semibold text-sm">قياس مسافة</span>
                        <i class="fas fa-road text-secondary fab-icon"></i>
                    </div>
                    <div id="fab-add-marker" class="fab-menu-item">
                        <span class="font-semibold text-sm">إضافة علامة</span>
                        <i class="fas fa-map-marker-alt text-danger fab-icon"></i>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- Loading Spinner Modal -->
    <div id="loading-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center">
        <div class="flex flex-col items-center bg-white p-8 rounded-lg shadow-xl">
            <div class="w-16 h-16 border-t-4 border-blue-800 border-solid rounded-full animate-spin"></div>
            <p class="mt-4 text-lg font-semibold text-gray-700">جاري معالجة الملف...</p>
        </div>
    </div>
    
    <!-- Notification Toast -->
    <div id="notification-toast" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 bg-gray-800 text-white py-3 px-6 rounded-lg shadow-lg z-50 transition-all duration-300">
        <p id="notification-message" class="flex items-center gap-2">
            <i class="fas fa-info-circle"></i>
            <span></span>
        </p>
    </div>

    <!-- Add/Edit Marker Modal -->
    <div id="marker-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-md card">
            <h3 id="marker-modal-title" class="text-lg font-bold mb-4 text-primary">إضافة علامة موضعية جديدة</h3>
            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">اسم العلامة (إلزامي)</label>
                    <input type="text" id="marker-name-input" placeholder="أدخل اسمًا للعلامة" class="p-3 border rounded-lg w-full text-sm focus:ring-2 focus:ring-primary focus:border-transparent">
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">وصف العلامة (اختياري)</label>
                    <textarea id="marker-desc-input" placeholder="أدخل وصفًا للعلامة" rows="3" class="p-3 border rounded-lg w-full text-sm focus:ring-2 focus:ring-primary focus:border-transparent"></textarea>
                </div>
        
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">أيقونة العلامة</label>
                    <div id="icon-preview" class="mb-4 p-4 border-2 border-dashed rounded-lg flex flex-col items-center justify-center h-32 bg-gray-50">
                        <span class="text-gray-500 text-sm">لا توجد أيقونة محددة</span>
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">أو الصق رمزًا تعبيريًا / رابط صورة</label>
                        <input type="text" id="marker-emoji-url-input" placeholder="مثال: 🌧️ أو https://example.com/icon.png" class="p-3 border rounded-lg w-full text-sm focus:ring-2 focus:ring-primary focus:border-transparent mb-4">
                    </div>

                    <!-- Section for Predefined Icons -->
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-gray-700 mb-2">أيقونات جاهزة:</label>
                        <div id="predefined-icons" class="grid grid-cols-8 gap-2 max-h-40 overflow-y-auto p-2 bg-gray-50 rounded-lg border">
                            <!-- Predefined Font Awesome icons will be injected here by JS -->
                        </div>
                    </div>

                    <!-- Section for Category Icons -->
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-gray-700 mb-2">أيقونات الفئات:</label>
                        <div id="category-icons" class="grid grid-cols-8 gap-2 max-h-40 overflow-y-auto p-2 bg-gray-50 rounded-lg border">
                            <!-- Category-specific Font Awesome icons will be injected here by JS -->
                        </div>
                    </div>

                    <div class="flex flex-col gap-3">
                        <label for="marker-image-upload" class="w-full text-center cursor-pointer bg-gray-100 border border-gray-300 text-gray-800 font-bold py-2.5 px-4 rounded-lg hover:bg-gray-200 transition-colors duration-300 flex items-center justify-center gap-2">
                            <i class="fas fa-image text-primary"></i>
                            <span>اختر صورة من الجهاز</span>
                            <input type="file" id="marker-image-upload" class="hidden" accept="image/*">
                        </label>
                        
                        <button id="remove-icon-btn" class="w-full text-center cursor-pointer bg-gray-200 border border-gray-300 text-gray-800 font-bold py-2.5 px-4 rounded-lg hover:bg-gray-300 transition-colors duration-300 flex items-center justify-center gap-2">
                            <i class="fas fa-trash-alt text-danger"></i>
                            <span>إزالة الأيقونة</span>
                        </button>
                    </div>
                </div>
            </div>
    
            <div class="flex justify-end gap-3 mt-6">
                <button id="cancel-marker-btn" class="bg-gray-300 text-gray-800 font-bold py-2.5 px-5 rounded-lg hover:bg-gray-400 transition-colors duration-300">إلغاء</button>
                <button id="confirm-marker-btn" class="bg-gradient-to-r from-primary to-blue-900 text-white font-bold py-2.5 px-5 rounded-lg hover:opacity-90 transition-all duration-300">حفظ العلامة</button>
            </div>
        </div>
    </div>
    
    <!-- Add Category Modal -->
    <div id="category-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-md card">
            <h3 id="category-modal-title" class="text-lg font-bold mb-4 text-primary">إضافة فئة جديدة</h3>
            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">اسم الفئة (إلزامي)</label>
                    <input type="text" id="category-name-input" placeholder="أدخل اسمًا للفئة" class="p-3 border rounded-lg w-full text-sm focus:ring-2 focus:ring-primary focus:border-transparent">
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">لون الفئة</label>
                    <input type="color" id="category-color-input" value="#3B82F6" class="w-full h-12 rounded-lg border">
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">أيقونة الفئة</label>
                    <div id="category-icon-preview" class="mb-4 p-4 border-2 border-dashed rounded-lg flex items-center justify-center h-24 bg-gray-100 text-3xl">
                        <i class="fas fa-map-marker text-gray-400"></i>
                    </div>
                    
                    <div class="space-y-3">
                        <input type="text" id="category-fa-icon-input" placeholder="أو أدخل اسم أيقونة Font Awesome (مثال: fa-car)" class="p-3 border rounded-lg w-full text-sm">
                        <input type="text" id="category-emoji-url-input" placeholder="أو الصق رمزًا تعبيريًا / رابط صورة" class="p-3 border rounded-lg w-full text-sm">
                        
                        <label for="category-image-upload" class="w-full text-center cursor-pointer bg-gray-100 border border-gray-300 text-gray-800 font-bold py-2.5 px-4 rounded-lg hover:bg-gray-200 flex items-center justify-center gap-2">
                            <i class="fas fa-upload text-primary"></i>
                            <span>أو ارفع صورة كأيقونة</span>
                            <input type="file" id="category-image-upload" class="hidden" accept="image/*">
                        </label>
                    </div>
                </div>
            </div>
    
            <div class="flex justify-end gap-3 mt-6">
                <button id="cancel-category-btn" class="bg-gray-300 text-gray-800 font-bold py-2.5 px-5 rounded-lg hover:bg-gray-400 transition-colors duration-300">إلغاء</button>
                <button id="confirm-category-btn" class="bg-gradient-to-r from-success to-emerald-700 text-white font-bold py-2.5 px-5 rounded-lg hover:opacity-90 transition-all duration-300">حفظ الفئة</button>
            </div>
        </div>
    </div>

    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <!-- KML parser (togeojson) -->
    <script src="https://unpkg.com/@mapbox/togeojson@0.16.0"></script>
    <!-- JSZip for KMZ extraction -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <!-- Leaflet.draw JS -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet.draw/1.0.4/leaflet.draw.js"></script>
    <!-- Leaflet.markercluster JS -->
    <script src="https://unpkg.com/leaflet.markercluster@1.5.3/dist/leaflet.markercluster.js"></script>
    <!-- Leaflet.GeometryUtil for measurements -->
    <script src="https://unpkg.com/leaflet-geometryutil@0.9.3/src/leaflet.geometryutil.js"></script>
    <!-- Tokml for GeoJSON to KML conversion -->
    <script src="https://cdn.jsdelivr.net/npm/@mapbox/tokml@0.4.0/tokml.min.js"></script>
    <!-- Leaflet Fullscreen JS -->
    <script src="https://api.mapbox.com/mapbox.js/plugins/leaflet-fullscreen/v1.0.1/Leaflet.fullscreen.min.js"></script>
    <!-- Leaflet Routing Machine JS -->
    <script src="https://unpkg.com/leaflet-routing-machine@3.2.12/dist/leaflet-routing-machine.js"></script>
    <!-- Leaflet Control Geocoder JS -->
    <script src="https://unpkg.com/leaflet-control-geocoder/dist/Control.Geocoder.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // --- 1. MAP & APP INITIALIZATION ---
            const osmLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
            });
            
            const satelliteLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
                attribution: 'Tiles &copy; Esri &mdash; Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community'
            });
            
            const map = L.map('map', {
                center: [24.466667, 39.6],
                zoom: 10,
                layers: [osmLayer],
                fullscreenControl: true
            });
            
            L.control.layers({
                "خريطة الشارع": osmLayer,
                "صور الأقمار الصناعية": satelliteLayer
            }, {}).addTo(map);
            
            map.on('mousemove', (e) => {
                const coords = e.latlng;
                document.getElementById('coordinates-display').textContent = 
                    `${coords.lat.toFixed(4)}, ${coords.lng.toFixed(4)}`;
            });

            // --- 2. STATE MANAGEMENT ---
            let appState = {
                globalIconSize: 32,
                categories: [
                    { id: 'traffic_accidents', name: 'الحوادث المرورية', icon: {type: 'fa', value: 'fa-car-burst'}, color: '#E74C3C', files: [] },
                    { id: 'kilometer_markers', name: 'علامات كيلومترية', icon: {type: 'fa', value: 'fa-road'}, color: '#D32F2F', files: [] },
                    { id: 'fences', name: 'السياج', icon: {type: 'fa', value: 'fa-border-all'}, color: '#34495E', files: [] },
                    { id: 'stray_animals', name: 'الحيوانات السائبة', icon: {type: 'fa', value: 'fa-paw'}, color: '#F39C12', files: [] },
                    { id: 'flood_flow', name: 'مواقع جريان السيول', icon: {type: 'fa', value: 'fa-water'}, color: '#3498DB', files: [] },
                    { id: 'water_pooling', name: 'مواقع تجمعات المياه', icon: {type: 'fa', value: 'fa-droplet'}, color: '#2980B9', files: [] },
                    { id: 'drifts', name: 'مواقع الإنجرافات', icon: {type: 'fa', value: 'fa-mountain'}, color: '#95A5A6', files: [] },
                    { id: 'fog_dust', name: 'مواقع الضباب والغبار', icon: {type: 'fa', value: 'fa-smog'}, color: '#7F8C8D', files: [] },
                    { id: 'contract_roads', name: 'طرق العقود', icon: {type: 'fa', value: 'fa-road'}, color: '#8E44AD', files: [] },
                    { id: 'drawn_features', name: 'الرسوم المخصصة', icon: {type: 'fa', value: 'fa-pencil-ruler'}, color: '#1B9C85', files: [] },
                    { id: 'other', name: 'أخرى', icon: {type: 'fa', value: 'fa-map-pin'}, color: '#27AE60', files: [] }
                ],
                layers: new Map(),
                searchMarker: null,
                activeDrawingHandler: null,
                drawnItems: L.featureGroup().addTo(map),
                liveMeasureTooltip: null,
                currentlyEditingLayer: null,
                currentlyEditingCategory: null,
                temporaryMarkerData: {},
                temporaryCategoryData: {},
                darkMode: false
            };

            appState.layers.set('drawn_features_group', { layer: appState.drawnItems, cluster: null });

            // --- 3. UI ELEMENTS ---
            const categoriesNav = document.getElementById('categories-nav');
            const iconSizeSlider = document.getElementById('icon-size-slider');
            const iconSizeValue = document.getElementById('icon-size-value');
            const searchCoordsBtn = document.getElementById('search-coords-btn');
            const searchAddressBtn = document.getElementById('search-address-btn');
            const measureToolDropdownBtn = document.getElementById('measure-tool-dropdown-btn');
            const measureToolDropdownMenu = document.getElementById('measure-tool-dropdown-menu');
            const addCustomMarkerBtn = document.getElementById('add-custom-marker-btn');
            const exportDrawingsBtn = document.getElementById('export-drawings-btn');
            const clearDrawingsBtn = document.getElementById('clear-drawings-btn');
            const fullscreenToggleBtn = document.getElementById('fullscreen-toggle-btn');
            const dropArea = document.getElementById('drop-area');
            const sidebarToggle = document.getElementById('sidebar-toggle');
            const mobileMenuToggle = document.getElementById('mobile-menu-toggle');
            const darkModeToggle = document.getElementById('dark-mode-toggle');
            const satelliteToggleBtn = document.getElementById('satellite-toggle-btn');
            const smartSearchInput = document.getElementById('smart-search-input');
            const resizer = document.getElementById('resizer');
            
            // Marker Modal Elements
            const markerModal = document.getElementById('marker-modal');
            const markerModalTitle = document.getElementById('marker-modal-title');
            const markerNameInput = document.getElementById('marker-name-input');
            const markerDescInput = document.getElementById('marker-desc-input');
            const cancelMarkerBtn = document.getElementById('cancel-marker-btn');
            const confirmMarkerBtn = document.getElementById('confirm-marker-btn');
            const predefinedIconsContainer = document.getElementById('predefined-icons');
            const categoryIconsContainer = document.getElementById('category-icons');
            const markerImageUpload = document.getElementById('marker-image-upload');
            const iconPreview = document.getElementById('icon-preview');
            const removeIconBtn = document.getElementById('remove-icon-btn');
            const markerEmojiUrlInput = document.getElementById('marker-emoji-url-input');
            
            // Category Modal Elements
            const categoryModal = document.getElementById('category-modal');
            const categoryModalTitle = document.getElementById('category-modal-title');
            const categoryNameInput = document.getElementById('category-name-input');
            const categoryColorInput = document.getElementById('category-color-input');
            const categoryIconPreview = document.getElementById('category-icon-preview');
            const categoryFaIconInput = document.getElementById('category-fa-icon-input');
            const categoryEmojiUrlInput = document.getElementById('category-emoji-url-input');
            const categoryImageUpload = document.getElementById('category-image-upload');
            const cancelCategoryBtn = document.getElementById('cancel-category-btn');
            const confirmCategoryBtn = document.getElementById('confirm-category-btn');
            const addCategoryBtn = document.getElementById('add-category-btn');

            const mobileFab = document.getElementById('mobile-fab');
            const fabMenu = document.getElementById('fab-menu');
            const fabAddMarker = document.getElementById('fab-add-marker');
            const fabMeasurePolyline = document.getElementById('fab-measure-polyline');
            const fabMeasurePolygon = document.getElementById('fab-measure-polygon');

            const PREDEFINED_ICONS = [
                { icon: 'fa-map-pin', color: '#D32F2F' }, { icon: 'fa-star', color: '#F1C40F' },
                { icon: 'fa-car', color: '#3498DB' }, { icon: 'fa-camera', color: '#9B59B6' },
                { icon: 'fa-tree', color: '#2ECC71' }, { icon: 'fa-building', color: '#7F8C8D' },
                { icon: 'fa-exclamation-triangle', color: '#E67E22' }, { icon: 'fa-info-circle', color: '#3498DB' },
                { icon: 'fa-home', color: '#1ABC9C' }, { icon: 'fa-flag', color: '#E74C3C' },
                { icon: 'fa-road', color: '#34495E' }, { icon: 'fa-gas-pump', color: '#F39C12' },
                { icon: 'fa-mosque', color: '#27AE60' }, { icon: 'fa-store', color: '#8E44AD' },
                { icon: 'fa-hospital', color: '#C0392B' }, { icon: 'fa-school', color: '#2980B9' },
                { icon: 'fa-cloud-showers-heavy', color: '#5DADE2' },
                { icon: '🐫', type: 'emoji', title: 'جمل' },
                { icon: '🐪', type: 'emoji', title: 'جمل بصنم' },
                { icon: '🐑', type: 'emoji', title: 'نعجة' },
                { icon: '🐏', type: 'emoji', title: 'كبش' },
                { icon: '🫏', type: 'emoji', title: 'حمار' }
            ];

            // --- 4. UI RENDERING & HELPERS ---
            function renderSidebar() {
                categoriesNav.innerHTML = '';
                
                appState.categories.forEach(category => {
                    const categoryAccordion = document.createElement('div');
                    categoryAccordion.className = 'bg-white rounded-lg shadow-sm mb-3 overflow-hidden card';
                    
                    let iconHtml = '';
                    if (category.icon) {
                        if (category.icon.type === 'fa' && category.icon.value) {
                            iconHtml = `<i class="fas ${category.icon.value}"></i>`;
                        } else if (category.icon.type === 'url' && category.icon.value) {
                            iconHtml = `<img src="${category.icon.value}" class="w-full h-full object-contain">`;
                        } else if (category.icon.type === 'emoji' && category.icon.value) {
                            iconHtml = `<span class="text-lg">${category.icon.value}</span>`;
                        }
                    }

                    let fileIconHtml = iconHtml; // Use the same for file list fallback

                    categoryAccordion.innerHTML = `
                        <div class="category-header">
                            <div class="flex items-center gap-3">
                                ${iconHtml ? `
                                    <div class="category-icon" style="background-color: ${category.color}20; color: ${category.color};">
                                        ${iconHtml}
                                    </div>
                                ` : `<span class="w-6 h-6 flex-shrink-0"></span>`}
                                <span class="truncate font-semibold">${category.name}</span>
                                <span class="file-count-badge">${category.files.length}</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <button class="edit-category-btn text-gray-400 hover:text-primary" data-category-id="${category.id}">
                                    <i class="fas fa-edit"></i>
                                </button>
                                <i class="fas fa-chevron-down transition-transform duration-300"></i>
                            </div>
                        </div>
                        <div class="file-list-container">
                            ${category.files.length === 0 ? `
                                <p class="text-xs text-gray-500 italic text-center py-2">لا توجد ملفات في هذه الفئة</p>
                            ` : category.files.map(file => `
                                <div class="file-item group">
                                    <input type="checkbox" id="check-${file.id}" data-file-id="${file.id}" class="form-checkbox h-4 w-4 rounded text-blue-800" ${file.visible ? 'checked' : ''}>
                                    <label for="check-${file.id}" class="flex items-center gap-2 cursor-pointer text-gray-600 hover:text-black flex-grow min-w-0">
                                        ${file.defaultIcon ? `
                                            <img src="${file.defaultIcon}" alt="أيقونة الملف" class="file-icon">
                                        ` : (fileIconHtml ? `
                                            <div class="category-icon" style="background-color: ${category.color}20; color: ${category.color}; font-size: 12px;">
                                                ${fileIconHtml}
                                            </div>
                                        ` : '')}
                                        <span class="truncate" title="${file.name}">${file.name}</span>
                                    </label>
                                    <div class="file-actions flex items-center gap-1 opacity-0 group-hover:opacity-100 transition-opacity">
                                        <button data-file-id="${file.id}" title="نقل الملف" class="move-file-btn text-gray-500 hover:text-primary p-2 rounded-full">
                                            <i class="fas fa-random"></i>
                                        </button>
                                        <button data-file-id="${file.id}" title="حذف الملف" class="remove-file-btn text-gray-500 hover:text-danger p-2 rounded-full">
                                            <i class="fas fa-trash-alt"></i>
                                        </button>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    `;
                    categoriesNav.appendChild(categoryAccordion);
                    
                    const header = categoryAccordion.querySelector('.category-header');
                    const container = categoryAccordion.querySelector('.file-list-container');
                    
                    header.addEventListener('click', () => {
                        container.classList.toggle('expanded');
                        header.querySelector('.fa-chevron-down').classList.toggle('rotate-180');
                    });
                    
                    const editButton = categoryAccordion.querySelector('.edit-category-btn');
                    editButton.addEventListener('click', (e) => {
                        e.stopPropagation();
                        const categoryId = editButton.dataset.categoryId;
                        const category = appState.categories.find(c => c.id === categoryId);
                        if (category) openCategoryModal('edit', category);
                    });
                });
                
                addDynamicEventListeners();
            }
            
            function showNotification(message, type = 'success') {
                const toast = document.getElementById('notification-toast');
                const messageP = document.getElementById('notification-message');
                const icon = messageP.querySelector('i');
                
                messageP.querySelector('span').textContent = message;
                toast.className = 'fixed bottom-5 left-1/2 -translate-x-1/2 text-white py-3 px-6 rounded-lg shadow-lg z-50 transition-all duration-300 flex items-center';
                
                if(type === 'success') {
                    toast.classList.add('bg-success');
                    icon.className = 'fas fa-check-circle';
                } else if (type === 'error') {
                    toast.classList.add('bg-danger');
                    icon.className = 'fas fa-exclamation-circle';
                } else if (type === 'info') {
                    toast.classList.add('bg-primary');
                    icon.className = 'fas fa-info-circle';
                } else {
                    toast.classList.add('bg-gray-800');
                }
                
                toast.classList.remove('hidden');
                setTimeout(() => toast.classList.add('hidden'), 3000);
            }

            // --- 5. ICON CREATION HELPERS ---
            function createIconForFeature(feature, category, fileDefaultIconUrl = null) {
                const size = appState.globalIconSize;
                const name = feature.properties.name || '';
                const customIconUrl = feature.properties.icon;

                if (fileDefaultIconUrl) {
                    const imgHtml = `<img src="${fileDefaultIconUrl}" style="width:${size}px; height:${size}px; object-fit: contain;" onerror="this.style.display='none'">`;
                    return L.divIcon({ html: imgHtml, className: 'bg-transparent border-0', iconSize: [size, size], iconAnchor: [size / 2, size] });
                }

                if (customIconUrl) {
                    const imgHtml = `<img src="${customIconUrl}" style="width:${size}px; height:${size}px; object-fit: contain;" onerror="this.style.display='none'">`;
                    return L.divIcon({ html: imgHtml, className: 'bg-transparent border-0', iconSize: [size, size], iconAnchor: [size / 2, size] });
                }

                if (category.id === 'kilometer_markers') {
                    const markerHtml = `<div style="width: ${size}px; height: ${size}px; font-size: ${size / 2.5}px; display: flex; align-items: center; justify-content: center; background-color: ${category.color}; border: 2px solid white; box-shadow: 0 2px 5px rgba(0,0,0,0.5); border-radius: 4px;">${name}</div>`;
                    return L.divIcon({ html: markerHtml, className: '', iconSize: [size, size], iconAnchor: [size / 2, size / 2] });
                }

                if (category.icon) {
                    let iconHtml = '';
                    const iconSize = size * 0.7;
                    if (category.icon.type === 'fa' && category.icon.value) {
                        iconHtml = `<i class="fas ${category.icon.value}" style="color: ${category.color}; font-size: ${iconSize}px; text-shadow: 1px 1px 3px rgba(0,0,0,0.5);"></i>`;
                    } else if (category.icon.type === 'url' && category.icon.value) {
                        iconHtml = `<img src="${category.icon.value}" style="width: 100%; height: 100%; object-fit: cover;">`;
                    } else if (category.icon.type === 'emoji' && category.icon.value) {
                         iconHtml = `<span style="font-size: ${iconSize}px;">${category.icon.value}</span>`;
                    }
                    if (iconHtml) {
                        const finalHtml = `<div style="display: flex; align-items: center; justify-content: center; width: ${size}px; height: ${size}px; background-color: white; border-radius: 50%; border: 2px solid white; box-shadow: 0 2px 5px rgba(0,0,0,0.5); overflow: hidden;">${iconHtml}</div>`;
                        return L.divIcon({ html: finalHtml, className: '', iconSize: [size, size], iconAnchor: [size / 2, size / 2] });
                    }
                }

                return L.divIcon({ html: '', className: 'bg-transparent border-0', iconSize: [1, 1], iconAnchor: [0, 0] });
            }


            function createSearchMarkerIcon() {
                const html = `<div class="search-marker-icon"><i class="fas fa-search-location"></i></div>`;
                return L.divIcon({ html: html, className: '', iconSize: [36, 36], iconAnchor: [18, 18] });
            }

            function createDrawnMarkerIcon(iconObject) {
                let iconHtml = '';
                let containerClass = 'drawn-marker-icon';

                if (iconObject && iconObject.type === 'fa') {
                    iconHtml = `<i class="fas ${iconObject.value}" style="color: ${iconObject.color || '#1E40AF'};"></i>`;
                } else if (iconObject && iconObject.type === 'emoji') {
                    iconHtml = `<span style="font-size: 24px;">${iconObject.value}</span>`;
                    containerClass += ' has-emoji';
                } else if (iconObject && iconObject.type === 'url') {
                    iconHtml = `<img src="${iconObject.value}" alt="Custom Marker">`;
                    containerClass += ' has-image';
                } else {
                    iconHtml = `<i class="fas fa-map-marker" style="color: #1E40AF;"></i>`;
                }

                const finalHtml = `<div class="${containerClass}">${iconHtml}</div>`;
                return L.divIcon({
                    html: finalHtml,
                    className: '',
                    iconSize: [40, 40],
                    iconAnchor: [20, 40],
                    popupAnchor: [0, -35]
                });
            }

            // --- 6. FILE & MAP LOGIC ---
            function generatePopupContent(layer) {
                const name = layer.featureData?.name || layer.feature?.properties?.name || 'علامة بدون اسم';
                const description = layer.featureData?.description || layer.feature?.properties?.description || '';
                const icon = layer.featureData?.icon;
                const layerId = L.stamp(layer);
                
                let content = `<div class="custom-popup">`;
                
                if (icon) {
                    if (icon.type === 'url') {
                        content += `<img src="${icon.value}" alt="صورة العلامة" class="popup-image">`;
                    } else if (icon.type === 'fa') {
                        content += `<div class="popup-icon"><i class="fas ${icon.value}" style="color: ${icon.color || '#3B82F6'};"></i></div>`;
                    } else if (icon.type === 'emoji') {
                        content += `<div class="popup-icon" style="font-size: 32px;">${icon.value}</div>`;
                    }
                }
                
                content += `<h4>${name}</h4>`;
                
                if (description) {
                    content += `<p>${description}</p>`;
                }
                
                content += `<button class="popup-edit-button" data-layer-id="${layerId}">
                    <i class="fas fa-edit"></i> تعديل العلامة
                </button></div>`;
                
                return content;
            }

            function processKMLContent(kmlText, fileName, category, fileDefaultIconUrl = null) {
                try {
                    const parser = new DOMParser();
                    const kmlDoc = parser.parseFromString(kmlText, 'text/xml');
                    const errorNode = kmlDoc.querySelector('parsererror');
                    if (errorNode) console.warn("KML parsing warning:", errorNode.textContent);
                    
                    const geojson = toGeoJSON.kml(kmlDoc);
                    if (!geojson || !geojson.features || geojson.features.length === 0) {
                        showNotification(`ملف "${fileName}" لا يحتوي على أي معالم جغرافية قابلة للعرض.`, 'error');
                        return;
                    }

                    const fileId = `file-${Date.now()}-${Math.random().toString(36).substring(2, 9)}`;
                    const markerClusterGroup = L.markerClusterGroup();

                    const layer = L.geoJSON(geojson, {
                        style: (feature) => ({ 
                            color: category.color, 
                            weight: 3, 
                            opacity: 0.8,
                            fillOpacity: 0.3
                        }),
                        pointToLayer: (feature, latlng) => {
                            const marker = L.marker(latlng, { 
                                icon: createIconForFeature(feature, category, fileDefaultIconUrl) 
                            });
                            
                            marker.featureData = {
                                name: feature.properties.name || '',
                                description: feature.properties.description || '',
                                icon: { 
                                    type: feature.properties.icon ? 'url' : (fileDefaultIconUrl ? 'url' : 'fa'),
                                    value: feature.properties.icon || fileDefaultIconUrl || category.icon.value,
                                    color: category.color
                                },
                                category: category,
                                source: 'kml'
                            };
                            
                            return marker;
                        },
                        onEachFeature: (feature, layer) => {
                            layer.bindPopup(() => generatePopupContent(layer), { minWidth: 250 });
                        }
                    });

                    markerClusterGroup.addLayer(layer);
                    map.addLayer(markerClusterGroup);
                    
                    appState.layers.set(fileId, { 
                        layer, 
                        cluster: markerClusterGroup, 
                        defaultIcon: fileDefaultIconUrl 
                    });
                    
                    category.files.push({ 
                        id: fileId, 
                        name: fileName, 
                        visible: true, 
                        defaultIcon: fileDefaultIconUrl 
                    });
                    
                    map.fitBounds(markerClusterGroup.getBounds().pad(0.1));
                    saveState();
                    renderSidebar();
                    showNotification(`تم تحميل "${fileName}" بنجاح في فئة "${category.name}".`, 'success');
                } catch (error) {
                    console.error('Error processing KML:', error);
                    showNotification(`خطأ في معالجة ملف KML: ${error.message}`, 'error');
                } finally {
                    document.getElementById('loading-modal').classList.add('hidden');
                }
            }
            
            function handleFileUpload(e) {
                const files = e.target.files;
                if (!files.length) return;

                let currentFileDefaultIcon = null;

                const modal = document.createElement('div');
                modal.className = 'fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4';
                modal.innerHTML = `
                    <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-sm">
                        <h3 class="text-lg font-bold mb-4 text-primary">اختر القائمة لإضافة الملفات إليها</h3>
                        <select id="category-select" class="w-full p-3 border rounded-lg mb-4 focus:ring-2 focus:ring-primary focus:border-transparent">
                            ${appState.categories.map(c => `<option value="${c.id}">${c.name}</option>`).join('')}
                        </select>
                        
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">أيقونة افتراضية للملف (اختياري):</label>
                            <div id="file-icon-preview" class="mb-3 p-4 border-2 border-dashed rounded-lg flex items-center justify-center h-32 bg-gray-50">
                                <span class="text-gray-500">لا توجد أيقونة للملف</span>
                            </div>
                            <label for="file-default-icon-upload" class="w-full text-center cursor-pointer bg-gray-100 border border-gray-300 text-gray-800 font-bold py-2.5 px-4 rounded-lg hover:bg-gray-200 transition-colors duration-300 flex items-center justify-center gap-2">
                                <i class="fas fa-image text-primary"></i>
                                <span>اختر صورة كأيقونة افتراضية</span>
                                <input type="file" id="file-default-icon-upload" class="hidden" accept="image/*">
                            </label>
                        </div>

                        <div class="flex justify-end gap-2 mt-5">
                            <button id="cancel-upload" class="bg-gray-300 text-gray-800 font-bold py-2 px-4 rounded-md hover:bg-gray-400">إلغاء</button>
                            <button id="confirm-upload" class="bg-primary text-white font-bold py-2 px-4 rounded-md hover:bg-blue-900">تأكيد التحميل</button>
                        </div>
                    </div>`;
                document.body.appendChild(modal);

                const fileIconPreview = modal.querySelector('#file-icon-preview');
                const fileDefaultIconUpload = modal.querySelector('#file-default-icon-upload');

                fileDefaultIconUpload.addEventListener('change', (e) => {
                    const file = e.target.files[0];
                    if (file && file.type.startsWith('image/')) {
                        const reader = new FileReader();
                        reader.onload = (event) => {
                            currentFileDefaultIcon = event.target.result;
                            fileIconPreview.innerHTML = `<img src="${currentFileDefaultIcon}" alt="معاينة أيقونة الملف" class="max-h-full max-w-full object-contain rounded">`;
                        };
                        reader.readAsDataURL(file);
                    } else {
                        showNotification('الرجاء اختيار ملف صورة صالح كأيقونة افتراضية.', 'error');
                        currentFileDefaultIcon = null;
                        fileIconPreview.innerHTML = `<span class="text-gray-500">لا توجد أيقونة للملف</span>`;
                    }
                });

                document.getElementById('cancel-upload').onclick = () => document.body.removeChild(modal);
                document.getElementById('confirm-upload').onclick = () => {
                    const categoryId = modal.querySelector('#category-select').value;
                    const category = appState.categories.find(c => c.id === categoryId);
                    
                    if (!category) {
                        showNotification('حدث خطأ: الفئة المحددة غير موجودة.', 'error');
                        return;
                    }
                    
                    document.getElementById('loading-modal').classList.remove('hidden');
                    
                    Array.from(files).forEach(file => {
                        const reader = new FileReader();
                        reader.onload = (event) => {
                            const content = event.target.result;
                            if (file.name.toLowerCase().endsWith('.kmz')) {
                                JSZip.loadAsync(content).then(zip => {
                                    const kmlFile = Object.keys(zip.files).find(name => name.toLowerCase().endsWith('.kml'));
                                    if (!kmlFile) throw new Error('ملف KML غير موجود في أرشيف KMZ');
                                    return zip.file(kmlFile).async('text');
                                }).then(kmlText => processKMLContent(kmlText, file.name, category, currentFileDefaultIcon))
                                .catch(error => {
                                    console.error('Error handling KMZ:', error);
                                    showNotification(`خطأ في معالجة ملف KMZ: ${error.message}`, 'error');
                                });
                            } else {
                                processKMLContent(content, file.name, category, currentFileDefaultIcon);
                            }
                        };
                        reader.onerror = () => showNotification(`خطأ في قراءة الملف: ${file.name}`, 'error');
                        if (file.name.toLowerCase().endsWith('.kmz')) reader.readAsArrayBuffer(file);
                        else reader.readAsText(file);
                    });
                    document.body.removeChild(modal);
                    e.target.value = '';
                    currentFileDefaultIcon = null;
                };
            }
            
            function updateAllIconSizes() {
                appState.layers.forEach((layerData, fileId) => {
                    if (layerData.cluster) {
                        const fileEntry = appState.categories.flatMap(cat => cat.files).find(f => f.id === fileId);
                        const fileDefaultIconUrl = fileEntry ? fileEntry.defaultIcon : null;

                        layerData.cluster.eachLayer(marker => {
                            if (marker.feature) {
                                const originalCategory = appState.categories.find(cat => cat.id === marker.featureData.category.id);
                                const newIcon = createIconForFeature(marker.feature, originalCategory, fileDefaultIconUrl);
                                marker.setIcon(newIcon);
                            }
                        });
                    }
                });
                
                appState.drawnItems.eachLayer(layer => {
                    if (layer instanceof L.Marker && layer.featureData?.icon) {
                        layer.setIcon(createDrawnMarkerIcon(layer.featureData.icon));
                    }
                });
                
                if (appState.searchMarker) {
                    appState.searchMarker.setIcon(createSearchMarkerIcon());
                }
            }

            // --- Search Functionality ---
            function searchCoordinates() {
                const lat = parseFloat(document.getElementById('latitude-input').value);
                const lng = parseFloat(document.getElementById('longitude-input').value);

                if (isNaN(lat) || isNaN(lng) || lat < -90 || lat > 90 || lng < -180 || lng > 180) {
                    showNotification('الرجاء إدخال إحداثيات خط طول وعرض صحيحة.', 'error'); 
                    return;
                }
                
                const searchLocation = L.latLng(lat, lng);
                
                if (appState.searchMarker) {
                    map.removeLayer(appState.searchMarker);
                }
                
                appState.searchMarker = L.marker(searchLocation, { 
                    icon: createSearchMarkerIcon(),
                    zIndexOffset: 1000
                }).addTo(map);
                
                appState.searchMarker.bindPopup(`
                    <div class="custom-popup">
                        <h4>نتيجة البحث</h4>
                        <p>
                            <b>الموقع:</b><br>
                            خط العرض: ${lat.toFixed(6)}<br>
                            خط الطول: ${lng.toFixed(6)}
                        </p>
                    </div>
                `).openPopup();
                
                map.flyTo(searchLocation, 15);
            }

            async function searchAddress() {
                const address = document.getElementById('address-input').value.trim();
                if (!address) { 
                    showNotification('الرجاء إدخال عنوان للبحث.', 'error'); 
                    return; 
                }
                
                showNotification('جاري البحث عن العنوان...', 'info');
                
                try {
                    const response = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(address)}&limit=1&accept-language=ar`);
                    const data = await response.json();
                    
                    if (data && data.length > 0) {
                        const { lat, lon, display_name } = data[0];
                        const searchLocation = L.latLng(lat, lon);
                        
                        if (appState.searchMarker) {
                            map.removeLayer(appState.searchMarker);
                        }
                        
                        appState.searchMarker = L.marker(searchLocation, { 
                            icon: createSearchMarkerIcon(),
                            zIndexOffset: 1000
                        }).addTo(map);
                        
                        appState.searchMarker.bindPopup(`
                            <div class="custom-popup">
                                <h4>نتيجة البحث</h4>
                                <p>
                                    <b>العنوان:</b> ${display_name}<br>
                                    <b>الإحداثيات:</b> ${parseFloat(lat).toFixed(6)}, ${parseFloat(lon).toFixed(6)}
                                </p>
                            </div>
                        `).openPopup();
                        
                        map.flyTo(searchLocation, 15);
                        showNotification('تم العثور على العنوان بنجاح.', 'success');
                    } else { 
                        showNotification('لم يتم العثور على نتائج لهذا العنوان.', 'error'); 
                    }
                } catch (error) { 
                    showNotification('حدث خطأ أثناء البحث عن العنوان.', 'error'); 
                }
            }

            // --- 7. DRAWING & MEASUREMENT LOGIC ---
            function deactivateActiveDrawingHandler() {
                if (appState.activeDrawingHandler) {
                    appState.activeDrawingHandler.disable();
                    appState.activeDrawingHandler = null;
                }
                map.off('click', handleCustomMarkerPlacement);
                if (appState.liveMeasureTooltip) {
                    appState.liveMeasureTooltip.remove();
                    appState.liveMeasureTooltip = null;
                }
                map.off('mousemove');
            }

            // --- Marker Modal Logic (Add & Edit) ---
            function populateIconSelectors() {
                predefinedIconsContainer.innerHTML = PREDEFINED_ICONS.map(iconObj => {
                    const type = iconObj.type || 'fa';
                    const value = iconObj.icon;
                    const title = iconObj.title || (type === 'fa' ? value.replace('fa-', '') : value);
                    const content = type === 'emoji'
                        ? value
                        : `<i class="fas ${value}" style="color: ${iconObj.color};"></i>`;

                    return `
                        <button class="p-2 rounded-lg hover:bg-gray-200 text-2xl transition-colors"
                                data-icon-type="${type}"
                                data-icon-value="${value}"
                                data-icon-color="${iconObj.color || ''}"
                                title="${title}">
                            ${content}
                        </button>
                    `;
                }).join('');

                categoryIconsContainer.innerHTML = appState.categories.filter(c => c.icon)
                    .map(category => `
                        <button class="p-2 rounded-lg hover:bg-gray-200 text-2xl transition-colors" 
                                data-icon-type="${category.icon.type}" 
                                data-icon-value="${category.icon.value}" 
                                data-icon-color="${category.color}" 
                                title="${category.name}">
                            ${category.icon.type === 'fa' ? `<i class="fas ${category.icon.value}" style="color: ${category.color};"></i>` : category.icon.value}
                        </button>
                    `).join('');

                [predefinedIconsContainer, categoryIconsContainer].forEach(container => {
                    container.addEventListener('click', (e) => {
                        const button = e.target.closest('button');
                        if (button) {
                            appState.temporaryMarkerData.icon = {
                                type: button.dataset.iconType,
                                value: button.dataset.iconValue,
                                color: button.dataset.iconColor
                            };
                            updateIconPreview();
                        }
                    });
                });
            }

            function updateIconPreview() {
                const icon = appState.temporaryMarkerData.icon;
                
                if (icon && icon.type === 'fa') {
                    iconPreview.innerHTML = `
                        <div class="text-4xl mb-2" style="color: ${icon.color || '#3B82F6'}">
                            <i class="fas ${icon.value}"></i>
                        </div>
                        <span class="text-sm text-gray-600">أيقونة: ${icon.value.replace('fa-', '')}</span>
                    `;
                } else if (icon && icon.type === 'emoji') {
                    iconPreview.innerHTML = `
                        <div class="text-4xl mb-2">${icon.value}</div>
                        <span class="text-sm text-gray-600">رمز: ${icon.value}</span>
                    `;
                } else if (icon && icon.type === 'url' && icon.value) {
                    iconPreview.innerHTML = `
                        <img src="${icon.value}" alt="معاينة الصورة" class="max-h-20 max-w-full object-contain rounded mb-2">
                        <span class="text-sm text-gray-600">صورة مخصصة</span>
                    `;
                } else {
                    iconPreview.innerHTML = `
                        <div class="text-4xl mb-2 text-gray-400">
                            <i class="fas fa-map-marker"></i>
                        </div>
                        <span class="text-sm text-gray-600">لا توجد أيقونة محددة</span>
                    `;
                }
            }
            
            function openMarkerModal(mode, layer = null) {
                appState.currentlyEditingLayer = layer;
                
                if (mode === 'add') {
                    markerModalTitle.textContent = 'إضافة علامة موضعية جديدة';
                    markerNameInput.value = '';
                    markerDescInput.value = '';
                    appState.temporaryMarkerData.latlng = null;
                    appState.temporaryMarkerData.icon = { type: 'fa', value: 'fa-map-pin', color: '#3B82F6' };
                } else {
                    markerModalTitle.textContent = 'تعديل العلامة';
                    const data = layer.featureData;
                    markerNameInput.value = data.name || '';
                    markerDescInput.value = data.description || '';
                    appState.temporaryMarkerData.icon = data.icon ? 
                        JSON.parse(JSON.stringify(data.icon)) : 
                        { type: 'fa', value: 'fa-map-pin', color: '#3B82F6' };
                }
                
                markerImageUpload.value = '';
                markerEmojiUrlInput.value = '';
                updateIconPreview();
                markerModal.classList.remove('hidden');
            }

            function handleCustomMarkerPlacement(e) {
                deactivateActiveDrawingHandler();
                appState.temporaryMarkerData.latlng = e.latlng;
                openMarkerModal('add');
            }

            cancelMarkerBtn.addEventListener('click', () => {
                markerModal.classList.add('hidden');
                appState.currentlyEditingLayer = null;
                showNotification('تم إلغاء العملية.', 'info');
            });

            confirmMarkerBtn.addEventListener('click', () => {
                const name = markerNameInput.value.trim();
                if (!name) {
                    showNotification('الرجاء إدخال اسم للعلامة.', 'error');
                    return;
                }
                
                const description = markerDescInput.value.trim();
                const icon = appState.temporaryMarkerData.icon;
                
                if (appState.currentlyEditingLayer) {
                    const layer = appState.currentlyEditingLayer;
                    layer.featureData.name = name;
                    layer.featureData.description = description;
                    layer.featureData.icon = icon;
                    
                    if (layer instanceof L.Marker) {
                         layer.setIcon(createDrawnMarkerIcon(icon));
                    }
                   
                    layer.closePopup();
                    layer.unbindPopup();
                    layer.bindPopup(() => generatePopupContent(layer), { minWidth: 250 });
                    showNotification('تم تحديث العلامة بنجاح.', 'success');
                } else {
                    const latlng = appState.temporaryMarkerData.latlng;
                    if (!latlng) {
                        showNotification('حدث خطأ: لم يتم تحديد موقع للعلامة.', 'error');
                        return;
                    }
                    
                    const marker = L.marker(latlng, { 
                        icon: createDrawnMarkerIcon(icon),
                        zIndexOffset: 500
                    });
                    
                    marker.featureData = {
                        name: name,
                        description: description,
                        icon: icon,
                        latlng: latlng,
                        source: 'custom'
                    };
                    
                    marker.feature = {
                        type: 'Feature',
                        properties: { name, description },
                        geometry: { type: 'Point', coordinates: [latlng.lng, latlng.lat] }
                    };

                    marker.addTo(appState.drawnItems);
                    marker.bindPopup(() => generatePopupContent(marker), { minWidth: 250 });
                    showNotification('تمت إضافة العلامة بنجاح.', 'success');
                }
                
                markerModal.classList.add('hidden');
                appState.currentlyEditingLayer = null;
                saveState();
                renderSidebar();
            });

            markerImageUpload.addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file && file.type.startsWith('image/')) {
                    const reader = new FileReader();
                    reader.onload = (event) => {
                        appState.temporaryMarkerData.icon = { 
                            type: 'url', 
                            value: event.target.result 
                        };
                        updateIconPreview();
                    };
                    reader.readAsDataURL(file);
                } else { 
                    showNotification('الرجاء اختيار ملف صورة صالح.', 'error'); 
                }
            });
            
            removeIconBtn.addEventListener('click', () => {
                appState.temporaryMarkerData.icon = null;
                markerEmojiUrlInput.value = '';
                updateIconPreview();
            });

            markerEmojiUrlInput.addEventListener('input', (e) => {
                const value = e.target.value.trim();
                if (!value) {
                    return;
                }
                if (value.startsWith('http') || value.startsWith('data:')) {
                    appState.temporaryMarkerData.icon = { type: 'url', value: value };
                } else {
                    appState.temporaryMarkerData.icon = { type: 'emoji', value: value };
                }
                updateIconPreview();
            });

            // --- 8. CATEGORY MANAGEMENT ---
            function updateCategoryIconPreview() {
                const icon = appState.temporaryCategoryData.icon;
                const color = document.getElementById('category-color-input').value;
                
                if (icon && icon.type === 'fa' && icon.value) {
                    categoryIconPreview.innerHTML = `<i class="fas ${icon.value}" style="color: ${color};"></i>`;
                } else if (icon && icon.type === 'emoji' && icon.value) {
                    categoryIconPreview.innerHTML = `<span style="font-size: 32px;">${icon.value}</span>`;
                } else if (icon && icon.type === 'url' && icon.value) {
                    categoryIconPreview.innerHTML = `<img src="${icon.value}" alt="معاينة" class="max-h-16 max-w-full object-contain rounded">`;
                } else {
                    categoryIconPreview.innerHTML = `<i class="fas fa-map-marker text-gray-400"></i>`;
                }
            }

            function openCategoryModal(mode, category = null) {
                appState.currentlyEditingCategory = category;
                
                if (mode === 'add') {
                    categoryModalTitle.textContent = 'إضافة فئة جديدة';
                    categoryNameInput.value = '';
                    categoryColorInput.value = '#3B82F6';
                    appState.temporaryCategoryData.icon = { type: 'fa', value: 'fa-map-marker' };
                    confirmCategoryBtn.textContent = 'حفظ الفئة';
                } else {
                    categoryModalTitle.textContent = 'تعديل الفئة';
                    categoryNameInput.value = category.name;
                    categoryColorInput.value = category.color;
                    appState.temporaryCategoryData.icon = category.icon ? JSON.parse(JSON.stringify(category.icon)) : { type: 'fa', value: 'fa-map-marker' };
                    confirmCategoryBtn.textContent = 'تحديث الفئة';
                }

                categoryFaIconInput.value = (appState.temporaryCategoryData.icon?.type === 'fa') ? appState.temporaryCategoryData.icon.value : '';
                categoryEmojiUrlInput.value = (appState.temporaryCategoryData.icon?.type === 'emoji' || appState.temporaryCategoryData.icon?.type === 'url') ? appState.temporaryCategoryData.icon.value : '';
                categoryImageUpload.value = '';

                updateCategoryIconPreview();
                categoryModal.classList.remove('hidden');
            }
            
            categoryColorInput.addEventListener('input', updateCategoryIconPreview);

            categoryFaIconInput.addEventListener('input', (e) => {
                const value = e.target.value.trim();
                categoryEmojiUrlInput.value = '';
                if (value) {
                    appState.temporaryCategoryData.icon = { type: 'fa', value: value };
                }
                updateCategoryIconPreview();
            });

            categoryEmojiUrlInput.addEventListener('input', (e) => {
                const value = e.target.value.trim();
                categoryFaIconInput.value = '';
                if (value.startsWith('http') || value.startsWith('data:')) {
                    appState.temporaryCategoryData.icon = { type: 'url', value: value };
                } else {
                    appState.temporaryCategoryData.icon = { type: 'emoji', value: value };
                }
                updateCategoryIconPreview();
            });

            categoryImageUpload.addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file && file.type.startsWith('image/')) {
                    const reader = new FileReader();
                    reader.onload = (event) => {
                        categoryFaIconInput.value = '';
                        categoryEmojiUrlInput.value = '';
                        appState.temporaryCategoryData.icon = { type: 'url', value: event.target.result };
                        updateCategoryIconPreview();
                    };
                    reader.readAsDataURL(file);
                }
            });

            cancelCategoryBtn.addEventListener('click', () => {
                categoryModal.classList.add('hidden');
                appState.currentlyEditingCategory = null;
            });
            
            confirmCategoryBtn.addEventListener('click', () => {
                const name = categoryNameInput.value.trim();
                if (!name) {
                    showNotification('الرجاء إدخال اسم للفئة.', 'error');
                    return;
                }
                
                const color = categoryColorInput.value;
                const icon = appState.temporaryCategoryData.icon;
                
                if (appState.currentlyEditingCategory) {
                    appState.currentlyEditingCategory.name = name;
                    appState.currentlyEditingCategory.color = color;
                    appState.currentlyEditingCategory.icon = icon;
                    showNotification(`تم تحديث الفئة "${name}" بنجاح.`, 'success');
                } else {
                    const newCategory = {
                        id: `custom_${Date.now()}`,
                        name: name,
                        icon: icon,
                        color: color,
                        files: []
                    };
                    appState.categories.push(newCategory);
                    showNotification(`تم إنشاء الفئة "${name}" بنجاح.`, 'success');
                }

                saveState();
                renderSidebar();
                categoryModal.classList.add('hidden');
                appState.currentlyEditingCategory = null;
            });
            
            addCategoryBtn.addEventListener('click', () => openCategoryModal('add'));

            // --- Toolbar Buttons Event Listeners ---
            measureToolDropdownBtn.addEventListener('click', () => measureToolDropdownMenu.classList.toggle('hidden'));
            document.addEventListener('click', (event) => {
                if (!measureToolDropdownBtn.contains(event.target) && !measureToolDropdownMenu.contains(event.target)) {
                    measureToolDropdownMenu.classList.add('hidden');
                }
            });

            function startPolylineMeasure() {
                deactivateActiveDrawingHandler();
                const drawer = new L.Draw.Polyline(map, { shapeOptions: { color: '#EF4444' } });
                appState.activeDrawingHandler = drawer;
                drawer.enable();
            }
            function startPolygonMeasure() {
                deactivateActiveDrawingHandler();
                const drawer = new L.Draw.Polygon(map, { shapeOptions: { color: '#3B82F6' } });
                appState.activeDrawingHandler = drawer;
                drawer.enable();
            }
            function startCircleMeasure() {
                deactivateActiveDrawingHandler();
                 const drawer = new L.Draw.Circle(map, { shapeOptions: { color: '#10B981' } });
                 appState.activeDrawingHandler = drawer;
                 drawer.enable();
            }


            document.getElementById('measure-polyline-btn').addEventListener('click', () => {
                measureToolDropdownMenu.classList.add('hidden');
                startPolylineMeasure();
            });
            document.getElementById('measure-polygon-btn').addEventListener('click', () => {
                measureToolDropdownMenu.classList.add('hidden');
                startPolygonMeasure();
            });
             document.getElementById('measure-circle-btn').addEventListener('click', () => {
                measureToolDropdownMenu.classList.add('hidden');
                startCircleMeasure();
            });

            addCustomMarkerBtn.addEventListener('click', () => {
                deactivateActiveDrawingHandler();
                showNotification('انقر على الخريطة لوضع علامة.', 'info');
                map.once('click', handleCustomMarkerPlacement);
            });

            exportDrawingsBtn.addEventListener('click', exportDrawnFeaturesAsKML);
            clearDrawingsBtn.addEventListener('click', () => {
                const modal = document.createElement('div');
                modal.className = 'fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4';
                modal.innerHTML = `
                    <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-sm">
                        <h3 class="text-lg font-bold mb-4 text-danger">تأكيد مسح الرسوم</h3>
                        <p class="mb-4">هل أنت متأكد أنك تريد مسح جميع الرسوم؟</p>
                        <div class="flex justify-end gap-2">
                            <button id="cancel" class="bg-gray-300 text-gray-800 font-bold py-2 px-4 rounded-md hover:bg-gray-400">إلغاء</button>
                            <button id="confirm" class="bg-danger text-white font-bold py-2 px-4 rounded-md hover:bg-red-700">مسح</button>
                        </div>
                    </div>`;
                document.body.appendChild(modal);
                modal.querySelector('#cancel').onclick = () => document.body.removeChild(modal);
                modal.querySelector('#confirm').onclick = () => {
                    appState.drawnItems.clearLayers();
                    saveState();
                    renderSidebar();
                    showNotification('تم مسح جميع الرسوم.', 'success');
                    document.body.removeChild(modal);
                };
            });

            fullscreenToggleBtn.addEventListener('click', () => map.toggleFullscreen());
            
            satelliteToggleBtn.addEventListener('click', () => {
                if (map.hasLayer(satelliteLayer)) {
                    map.removeLayer(satelliteLayer);
                    map.addLayer(osmLayer);
                    satelliteToggleBtn.innerHTML = '<i class="fas fa-satellite mr-2 text-green-600"></i> صور الأقمار';
                    showNotification('تم التبديل إلى خريطة الشارع', 'info');
                } else {
                    map.removeLayer(osmLayer);
                    map.addLayer(satelliteLayer);
                    satelliteToggleBtn.innerHTML = '<i class="fas fa-map mr-2 text-blue-600"></i> خريطة الشارع';
                    showNotification('تم التبديل إلى صور الأقمار الصناعية', 'info');
                }
            });
            
            map.on(L.Draw.Event.CREATED, function (event) {
                deactivateActiveDrawingHandler();
                const layer = event.layer;
                let popupContent = ``, name = '';

                if (event.layerType === 'polyline') {
                    const distance = L.GeometryUtil.polylineDistance(layer, map.options.crs.distance);
                    popupContent = `<div class="custom-popup"><h4>خط مرسوم</h4><p>المسافة: <b>${(distance / 1000).toFixed(2)} كم</b></p></div>`;
                    name = `خط (${(distance / 1000).toFixed(2)} كم)`;
                } else if (['polygon', 'rectangle'].includes(event.layerType)) {
                    const area = L.GeometryUtil.geodesicArea(layer.getLatLngs()[0]);
                    popupContent = `<div class="custom-popup"><h4>شكل مرسوم</h4><p>المساحة: <b>${(area / 1000000).toFixed(2)} كم²</b></p></div>`;
                    name = `مضلع (${(area / 1000000).toFixed(2)} كم²)`;
                } else if (event.layerType === 'circle') {
                    const radius = layer.getRadius();
                    const area = Math.PI * Math.pow(radius, 2);
                    popupContent = `<div class="custom-popup"><h4>دائرة مرسومة</h4><p>نصف القطر: <b>${(radius / 1000).toFixed(2)} كم</b></p><p>المساحة: <b>${(area / 1000000).toFixed(2)} كم²</b></p></div>`;
                    name = `دائرة (${(radius / 1000).toFixed(2)} كم)`;
                }
                
                layer.bindPopup(popupContent).openPopup();
                layer.feature = {
                    type: 'Feature',
                    properties: { name },
                    geometry: layer.toGeoJSON().geometry
                };
                layer.addTo(appState.drawnItems);
                saveState();
                renderSidebar();
            });
            
            map.on('popupopen', (e) => {
                const popupNode = e.popup.getElement();
                const editBtn = popupNode.querySelector('.popup-edit-button');
                if (editBtn) {
                    editBtn.addEventListener('click', () => {
                        const layerId = editBtn.dataset.layerId;
                        let targetLayer = null;
                        
                        targetLayer = appState.drawnItems.getLayer(layerId);

                        if (!targetLayer) {
                            appState.layers.forEach(layerData => {
                                if (layerData.cluster && !targetLayer) {
                                    layerData.cluster.eachLayer(layer => {
                                        if (L.stamp(layer) == layerId) {
                                            targetLayer = layer;
                                        }
                                    });
                                }
                            });
                        }

                        if (targetLayer) {
                            map.closePopup();
                            openMarkerModal('edit', targetLayer);
                        } else {
                            console.error("Could not find layer with ID:", layerId);
                        }
                    });
                }
            });


            // --- 9. EXPORT & STATE MANAGEMENT ---
            function exportDrawnFeaturesAsKML() {
                if (appState.drawnItems.getLayers().length === 0) {
                    showNotification('لا توجد رسوم لتصديرها.', 'info'); 
                    return;
                }
                
                const geoJsonCollection = appState.drawnItems.toGeoJSON();
                let i = 0;
                
                appState.drawnItems.eachLayer(layer => {
                    const feature = geoJsonCollection.features[i];
                    if (layer.featureData) {
                        feature.properties.name = layer.featureData.name || 'علامة مخصصة';
                        feature.properties.description = layer.featureData.description || '';
                        if (layer.featureData.icon?.type === 'url') {
                            feature.properties.icon = layer.featureData.icon.value;
                        }
                    } else if (layer.getPopup()) {
                        const popupHtml = layer.getPopup().getContent();
                        const tempDiv = document.createElement('div');
                        tempDiv.innerHTML = popupHtml;
                        feature.properties.name = tempDiv.querySelector('h4')?.innerText || 'شكل مرسوم';
                        feature.properties.description = tempDiv.querySelector('p')?.innerText || '';
                    }
                    i++;
                });

                try {
                    const kmlString = tokml(geoJsonCollection, { 
                        documentName: 'الرسوم المخصصة', 
                        name: 'name', 
                        description: 'description', 
                        simplestyle: true 
                    });
                    
                    const blob = new Blob([kmlString], { type: 'application/vnd.google-earth.kml+xml' });
                    const a = document.createElement('a');
                    a.href = URL.createObjectURL(blob);
                    a.download = 'رسومات_خريطتي.kml';
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(a.href);
                    
                    showNotification('تم تصدير الرسوم كملف KML.', 'success');
                } catch (error) { 
                    showNotification('حدث خطأ أثناء تصدير ملف KML.', 'error'); 
                }
            }

            function saveState() {
                const serializableDrawnItems = [];
                appState.drawnItems.eachLayer(layer => {
                    const geoJson = layer.toGeoJSON();
                    geoJson.properties.featureData = layer.featureData;
                    if (layer instanceof L.Circle) {
                         geoJson.properties.isCircle = true;
                         geoJson.properties.radius = layer.getRadius();
                    }
                    serializableDrawnItems.push(geoJson);
                });

                const stateToSave = {
                    categories: appState.categories.map(c => ({...c, files: c.files.map(f => ({...f}))})),
                    globalIconSize: appState.globalIconSize,
                    drawnItemsGeoJson: serializableDrawnItems,
                    darkMode: appState.darkMode,
                    sidebarWidth: document.documentElement.style.getPropertyValue('--sidebar-width') || '400px'
                };
                
                localStorage.setItem('advancedMapState', JSON.stringify(stateToSave));
            }

            function loadState() {
                const savedState = localStorage.getItem('advancedMapState');
                if (savedState) {
                    const parsed = JSON.parse(savedState);
                    appState.globalIconSize = parsed.globalIconSize || 32;
                    iconSizeSlider.value = appState.globalIconSize;
                    iconSizeValue.textContent = appState.globalIconSize;
                    
                    const savedWidth = parsed.sidebarWidth || '400px';
                    document.documentElement.style.setProperty('--sidebar-width', savedWidth);

                    appState.categories.forEach(c => c.files = []);
                    if(parsed.categories) {
                        const newCategoriesMap = new Map(appState.categories.map(c => [c.id, c]));
                        parsed.categories.forEach(savedCat => {
                            if (newCategoriesMap.has(savedCat.id)) {
                                newCategoriesMap.get(savedCat.id).files = savedCat.files || [];
                                // Compatibility for old state without icon objects
                                if (typeof newCategoriesMap.get(savedCat.id).icon === 'string') {
                                    newCategoriesMap.get(savedCat.id).icon = { type: 'fa', value: newCategoriesMap.get(savedCat.id).icon };
                                }
                            } else {
                                if (typeof savedCat.icon === 'string') {
                                     savedCat.icon = { type: 'fa', value: savedCat.icon };
                                }
                                newCategoriesMap.set(savedCat.id, savedCat);
                            }
                        });
                        appState.categories = Array.from(newCategoriesMap.values());
                    }
                    
                    appState.drawnItems.clearLayers();
                    if (parsed.drawnItemsGeoJson) {
                        parsed.drawnItemsGeoJson.forEach(geoJson => {
                            let layer;
                            if (geoJson.properties?.isCircle) {
                                layer = L.circle(geoJson.geometry.coordinates.reverse(), { radius: geoJson.properties.radius });
                            } else {
                                layer = L.geoJSON(geoJson).getLayers()[0];
                            }
                            
                            if (geoJson.properties.featureData) {
                                layer.featureData = geoJson.properties.featureData;
                                if (layer instanceof L.Marker) {
                                    if (layer.featureData.source === 'custom' && layer.featureData.icon) {
                                        layer.setIcon(createDrawnMarkerIcon(layer.featureData.icon));
                                    }
                                }
                            }
                            layer.feature = geoJson; 
                            layer.bindPopup(() => generatePopupContent(layer), { minWidth: 250 });
                            layer.addTo(appState.drawnItems);
                        });
                    }
                    
                    if (parsed.darkMode) {
                        toggleDarkMode();
                    }
                    
                    showNotification('تم استعادة الجلسة السابقة.', 'info');
                }
                renderSidebar();
            }
            
            function clearAllData() {
                const modal = document.createElement('div');
                modal.className = 'fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4';
                modal.innerHTML = `
                    <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-sm">
                        <h3 class="text-lg font-bold mb-4 text-danger">تأكيد الحذف</h3>
                        <p class="mb-4">هل أنت متأكد من مسح جميع الملفات والبيانات؟</p>
                        <div class="flex justify-end gap-2">
                            <button id="cancel" class="bg-gray-300 text-gray-800 font-bold py-2 px-4 rounded-md hover:bg-gray-400">إلغاء</button>
                            <button id="confirm" class="bg-danger text-white font-bold py-2 px-4 rounded-md hover:bg-red-700">مسح الكل</button>
                        </div>
                    </div>`;
                document.body.appendChild(modal);
                modal.querySelector('#cancel').onclick = () => document.body.removeChild(modal);
                modal.querySelector('#confirm').onclick = () => {
                    appState.layers.forEach(layerData => {
                        if (layerData.cluster) map.removeLayer(layerData.cluster);
                        if (layerData.layer) map.removeLayer(layerData.layer);
                    });
                    appState.layers.clear();
                    
                    appState.categories = appState.categories.filter(c => !c.id.startsWith('custom_'));
                    appState.categories.forEach(c => c.files = []);
                    
                    if (appState.searchMarker) map.removeLayer(appState.searchMarker);
                    appState.searchMarker = null;
                    appState.drawnItems.clearLayers();
                    localStorage.removeItem('advancedMapState');
                    renderSidebar();
                    showNotification('تم مسح جميع البيانات.', 'success');
                    document.body.removeChild(modal);
                };
            }

            function openMoveFileModal(fileId) {
                let sourceCategory = null;
                let fileToMove = null;

                for (const category of appState.categories) {
                    const file = category.files.find(f => f.id === fileId);
                    if (file) {
                        fileToMove = file;
                        sourceCategory = category;
                        break;
                    }
                }

                if (!fileToMove || !sourceCategory) {
                    showNotification('لم يتم العثور على الملف.', 'error');
                    return;
                }

                const destinationCategories = appState.categories.filter(c => c.id !== sourceCategory.id);

                const modal = document.createElement('div');
                modal.className = 'fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4';
                modal.innerHTML = `
                    <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-sm">
                        <h3 class="text-lg font-bold mb-4 text-primary">نقل ملف "${fileToMove.name}"</h3>
                        <p class="mb-2">اختر القائمة الجديدة:</p>
                        <select id="destination-category-select" class="w-full p-3 border rounded-lg mb-4">
                            ${destinationCategories.map(c => `<option value="${c.id}">${c.name}</option>`).join('')}
                        </select>
                        <div class="flex justify-end gap-2 mt-4">
                            <button id="cancel-move" class="bg-gray-300 text-gray-800 font-bold py-2 px-4 rounded-md hover:bg-gray-400">إلغاء</button>
                            <button id="confirm-move" class="bg-primary text-white font-bold py-2 px-4 rounded-md hover:bg-blue-900">نقل</button>
                        </div>
                    </div>`;
                document.body.appendChild(modal);

                modal.querySelector('#cancel-move').onclick = () => document.body.removeChild(modal);
                modal.querySelector('#confirm-move').onclick = () => {
                    const newCategoryId = modal.querySelector('#destination-category-select').value;
                    const newCategory = appState.categories.find(c => c.id === newCategoryId);

                    if (newCategory) {
                        sourceCategory.files = sourceCategory.files.filter(f => f.id !== fileId);
                        newCategory.files.push(fileToMove);

                        saveState();
                        renderSidebar();
                        showNotification(`تم نقل الملف إلى "${newCategory.name}" بنجاح.`, 'success');
                    }
                    document.body.removeChild(modal);
                };
            }

            function addDynamicEventListeners() {
                document.querySelectorAll('.form-checkbox').forEach(cb => cb.addEventListener('change', e => {
                    const fileId = e.target.dataset.fileId;
                    const layerData = appState.layers.get(fileId);
                    if (layerData && layerData.cluster) {
                        if (e.target.checked) map.addLayer(layerData.cluster);
                        else map.removeLayer(layerData.cluster);
                    }
                    appState.categories.forEach(cat => cat.files.forEach(file => { if (file.id === fileId) file.visible = e.target.checked; }));
                    saveState();
                }));

                document.querySelectorAll('.remove-file-btn').forEach(btn => btn.addEventListener('click', e => {
                    const fileId = e.currentTarget.dataset.fileId;
                     const modal = document.createElement('div');
                     modal.className = 'fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4';
                     modal.innerHTML = `
                        <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-sm">
                            <h3 class="text-lg font-bold mb-4 text-danger">تأكيد الحذف</h3>
                            <p class="mb-4">هل أنت متأكد من حذف هذا الملف؟</p>
                            <div class="flex justify-end gap-2">
                                <button id="cancel" class="bg-gray-300 text-gray-800 font-bold py-2 px-4 rounded-md hover:bg-gray-400">إلغاء</button>
                                <button id="confirm" class="bg-danger text-white font-bold py-2 px-4 rounded-md hover:bg-red-700">حذف</button>
                            </div>
                        </div>`;
                     document.body.appendChild(modal);
                     modal.querySelector('#cancel').onclick = () => document.body.removeChild(modal);
                     modal.querySelector('#confirm').onclick = () => {
                        if (appState.layers.has(fileId)) {
                            map.removeLayer(appState.layers.get(fileId).cluster);
                            appState.layers.delete(fileId);
                        }
                        appState.categories.forEach(cat => cat.files = cat.files.filter(f => f.id !== fileId));
                        saveState();
                        renderSidebar();
                        showNotification('تم حذف الملف.', 'info');
                        document.body.removeChild(modal);
                    };
                }));
                
                document.querySelectorAll('.move-file-btn').forEach(btn => btn.addEventListener('click', e => {
                    const fileId = e.currentTarget.dataset.fileId;
                    openMoveFileModal(fileId);
                }));
            }
            
            // --- 10. DRAG AND DROP HANDLING ---
            function preventDefaults(e) {
                e.preventDefault();
                e.stopPropagation();
            }
            
            function highlightDropArea() { dropArea.classList.add('active'); }
            function unhighlightDropArea() { dropArea.classList.remove('active'); }
            
            function handleDrop(e) {
                const dt = e.dataTransfer;
                const files = dt.files;
                document.getElementById('kmz-file').files = files;
                handleFileUpload({ target: document.getElementById('kmz-file') });
            }
            
            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
                dropArea.addEventListener(eventName, preventDefaults, false);
                document.body.addEventListener(eventName, preventDefaults, false);
            });
            ['dragenter', 'dragover'].forEach(eventName => dropArea.addEventListener(eventName, highlightDropArea, false));
            ['dragleave', 'drop'].forEach(eventName => dropArea.addEventListener(eventName, unhighlightDropArea, false));
            dropArea.addEventListener('drop', handleDrop, false);
            dropArea.addEventListener('click', () => document.getElementById('kmz-file').click());

            // --- 11. SIDEBAR RESIZING LOGIC ---
            const resizeSidebar = (e) => {
                const newWidth = document.body.clientWidth - e.clientX;
                if (newWidth > 250 && newWidth < 800) {
                    document.documentElement.style.setProperty('--sidebar-width', `${newWidth}px`);
                }
            };

            resizer.addEventListener('mousedown', (e) => {
                e.preventDefault();
                document.addEventListener('mousemove', resizeSidebar);
                document.addEventListener('mouseup', () => {
                    document.removeEventListener('mousemove', resizeSidebar);
                    saveState();
                });
            });

            // --- 12. INITIAL LOAD & EVENT LISTENERS ---
            document.getElementById('kmz-file').addEventListener('change', handleFileUpload);
            document.getElementById('clear-all-btn').addEventListener('click', clearAllData);
            
            iconSizeSlider.addEventListener('input', (e) => {
                appState.globalIconSize = parseInt(e.target.value, 10);
                iconSizeValue.textContent = appState.globalIconSize;
                updateAllIconSizes();
            });
            iconSizeSlider.addEventListener('change', saveState);
            
            searchCoordsBtn.addEventListener('click', searchCoordinates);
            searchAddressBtn.addEventListener('click', searchAddress);
            
            sidebarToggle.addEventListener('click', () => document.getElementById('sidebar').classList.remove('active'));
            mobileMenuToggle.addEventListener('click', () => document.getElementById('sidebar').classList.toggle('active'));
            
            function toggleDarkMode() {
                appState.darkMode = !appState.darkMode;
                document.body.classList.toggle('dark-mode', appState.darkMode);
                darkModeToggle.classList.toggle('dark', appState.darkMode);
                saveState();
            }
            darkModeToggle.addEventListener('click', toggleDarkMode);
            
            smartSearchInput.addEventListener('input', (e) => {
                const searchTerm = e.target.value.toLowerCase();
            });
            
            document.querySelector('.overlay').addEventListener('click', () => {
                document.getElementById('sidebar').classList.remove('active');
            });

            function toggleFabMenu() {
                mobileFab.classList.toggle('active');
                const icon = mobileFab.querySelector('i');
                if (mobileFab.classList.contains('active')) {
                    icon.classList.remove('fa-plus');
                    icon.classList.add('fa-times');
                    mobileFab.style.transform = 'rotate(45deg)';
                } else {
                    icon.classList.remove('fa-times');
                    icon.classList.add('fa-plus');
                    mobileFab.style.transform = 'rotate(0deg)';
                }
            }
            mobileFab.addEventListener('click', toggleFabMenu);
            
            fabAddMarker.addEventListener('click', () => {
                toggleFabMenu();
                deactivateActiveDrawingHandler();
                showNotification('انقر على الخريطة لوضع علامة.', 'info');
                map.once('click', handleCustomMarkerPlacement);
            });
            fabMeasurePolyline.addEventListener('click', () => {
                toggleFabMenu();
                startPolylineMeasure();
            });
            fabMeasurePolygon.addEventListener('click', () => {
                toggleFabMenu();
                startPolygonMeasure();
            });
            
            populateIconSelectors();
            loadState();
        });
    </script>
</body>
</html>

