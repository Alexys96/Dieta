<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Piano Nutrizionale Alessandro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f3f4f6; }
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.3s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .day-btn.active { background-color: #2563eb; color: white; border-color: #2563eb; }
        .meal-card:hover { transform: translateY(-2px); transition: all 0.2s; }
    </style>
</head>
<body class="text-slate-800 pb-10">

    <!-- Header & Macro Summary -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-4xl mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <h1 class="text-xl font-bold text-slate-900"><i class="fas fa-dumbbell text-blue-600 mr-2"></i>Piano Alessandro</h1>
                <button onclick="window.print()" class="text-sm text-slate-500 hover:text-blue-600 hidden md:block"><i class="fas fa-print"></i> Stampa</button>
            </div>
        </div>
    </header>

    <main class="max-w-4xl mx-auto px-4 mt-6">

        <!-- Macro Overview Cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
            <!-- Giorni ON -->
            <div class="bg-blue-50 border-l-4 border-blue-600 p-4 rounded-lg shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <h2 class="font-bold text-blue-900">Giorni Allenamento (ON)</h2>
                    <i class="fas fa-bolt text-blue-500 text-xl"></i>
                </div>
                <p class="text-2xl font-bold text-slate-800">~2.350 kcal</p>
                <div class="text-sm text-slate-600 mt-2 flex justify-between">
                    <span><i class="fas fa-drumstick-bite mr-1"></i>PRO: 160g</span>
                    <span><i class="fas fa-bread-slice mr-1"></i>CHO: 270g</span>
                    <span><i class="fas fa-oil-can mr-1"></i>FAT: 70g</span>
                </div>
            </div>

            <!-- Giorni OFF -->
            <div class="bg-green-50 border-l-4 border-green-600 p-4 rounded-lg shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <h2 class="font-bold text-green-900">Giorni Riposo (OFF/IF)</h2>
                    <i class="fas fa-leaf text-green-500 text-xl"></i>
                </div>
                <p class="text-2xl font-bold text-slate-800">~1.900 kcal</p>
                <div class="text-sm text-slate-600 mt-2 flex justify-between">
                    <span><i class="fas fa-drumstick-bite mr-1"></i>PRO: 160g</span>
                    <span><i class="fas fa-bread-slice mr-1"></i>CHO: 150g</span>
                    <span><i class="fas fa-oil-can mr-1"></i>FAT: 75g</span>
                </div>
            </div>
        </div>

        <!-- Main Navigation Tabs -->
        <div class="flex space-x-1 bg-white p-1 rounded-xl shadow-sm mb-6 overflow-x-auto">
            <button onclick="switchMainTab('calendar')" id="btn-calendar" class="flex-1 py-2 px-4 rounded-lg text-sm font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200 transition-colors whitespace-nowrap active-main-tab bg-blue-600 text-white shadow">
                <i class="far fa-calendar-alt mr-2"></i>Calendario
            </button>
            <button onclick="switchMainTab('yogurt')" id="btn-yogurt" class="flex-1 py-2 px-4 rounded-lg text-sm font-semibold bg-white text-slate-600 hover:bg-slate-50 transition-colors whitespace-nowrap">
                <i class="fas fa-exchange-alt mr-2"></i>Sostituzioni Yogurt
            </button>
            <button onclick="switchMainTab('carbs')" id="btn-carbs" class="flex-1 py-2 px-4 rounded-lg text-sm font-semibold bg-white text-slate-600 hover:bg-slate-50 transition-colors whitespace-nowrap">
                <i class="fas fa-wheat mr-2"></i>Guida Carbo
            </button>
        </div>

        <!-- CONTENT 1: CALENDAR -->
        <div id="calendar" class="tab-content active">
            
            <!-- Day Selector -->
            <div class="flex overflow-x-auto space-x-2 pb-4 mb-2 no-scrollbar">
                <button onclick="openDay('lun')" class="day-btn active flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Lun (Push)</button>
                <button onclick="openDay('mar')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Mar (Rest+IF)</button>
                <button onclick="openDay('mer')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Mer (Pull)</button>
                <button onclick="openDay('gio')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Gio (Rest+IF)</button>
                <button onclick="openDay('ven')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Ven (Legs)</button>
                <button onclick="openDay('sab')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Sab (Active)</button>
                <button onclick="openDay('dom')" class="day-btn flex-shrink-0 px-4 py-2 rounded-full border border-slate-200 bg-white text-slate-600 text-sm font-medium transition-colors">Dom (Rest)</button>
            </div>

            <!-- Days Content -->
            <div id="day-container">
                <!-- LUNEDI -->
                <div id="lun" class="day-content">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-blue-100 text-blue-700 rounded-full text-xs font-bold uppercase tracking-wide">Allenamento Push</span>
                        <span class="text-slate-500 text-sm">Target: Alto Carbo</span>
                    </div>
                    <div class="space-y-4">
                        <!-- Colazione -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-yellow-400"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Colazione (08:00)</h3>
                            <p class="text-sm text-slate-500 mb-2 italic">Energia a lento rilascio.</p>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Yogurt Greco 0%: <strong>200g</strong></li>
                                <li>• Fiocchi d'avena: <strong>80g</strong></li>
                                <li>• Frutti di bosco: <strong>50g</strong></li>
                                <li>• Mandorle: <strong>15g</strong></li>
                            </ul>
                        </div>
                        <!-- Pranzo -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (13:00)</h3>
                            <p class="text-sm text-slate-500 mb-2 italic">Ricarica glicogeno e proteine.</p>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Riso basmati: <strong>100g</strong></li>
                                <li>• Petto di pollo: <strong>180g</strong></li>
                                <li>• Verdure a foglia verde</li>
                                <li>• Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                        <!-- Spuntino -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pre-Workout (16:30)</h3>
                            <p class="text-sm text-slate-500 mb-2 italic">Energia rapida.</p>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Gallette di riso: <strong>4 pezzi</strong></li>
                                <li>• Fesa di tacchino: <strong>80g</strong></li>
                                <li>• Banana: <strong>1</strong></li>
                            </ul>
                        </div>
                        <!-- Cena -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena Post-WO (20:00)</h3>
                            <p class="text-sm text-slate-500 mb-2 italic">Recupero muscolare.</p>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Patate dolci: <strong>350g</strong></li>
                                <li>• Merluzzo: <strong>200g</strong></li>
                                <li>• Broccoli</li>
                                <li>• Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- MARTEDI -->
                <div id="mar" class="day-content hidden">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-green-100 text-green-700 rounded-full text-xs font-bold uppercase tracking-wide">Riposo + Intermittent Fasting</span>
                    </div>
                    <div class="space-y-4">
                        <!-- Mattina -->
                        <div class="bg-slate-100 p-4 rounded-xl border border-slate-200 text-center">
                            <i class="fas fa-coffee text-slate-400 text-2xl mb-2"></i>
                            <h3 class="font-bold text-slate-700">Mattina: Digiuno</h3>
                            <p class="text-sm text-slate-500">Acqua, tè verde o caffè amaro.</p>
                        </div>
                        <!-- Pranzo -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (Rottura - 13:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Salmone: <strong>180g</strong></li>
                                <li>• Quinoa: <strong>80g</strong></li>
                                <li>• Zucchine + Avocado <strong>50g</strong></li>
                                <li>• Olio EVO: <strong>15g</strong></li>
                            </ul>
                        </div>
                        <!-- Spuntino -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Spuntino (17:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Yogurt Greco 0%: <strong>200g</strong></li>
                                <li>• Noci: <strong>20g</strong></li>
                            </ul>
                        </div>
                        <!-- Cena -->
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena (20:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Frittata: <strong>3 uova + 100g albumi</strong></li>
                                <li>• Spinaci</li>
                                <li>• Pane integrale: <strong>40g</strong></li>
                                <li>• Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- MERCOLEDI -->
                <div id="mer" class="day-content hidden">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-blue-100 text-blue-700 rounded-full text-xs font-bold uppercase tracking-wide">Allenamento Pull</span>
                    </div>
                    <div class="space-y-4">
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-yellow-400"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Colazione (08:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Porridge: <strong>80g Avena + 30g Proteine</strong></li>
                                <li>• Mela: <strong>1</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (13:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Pasta integrale: <strong>100g</strong></li>
                                <li>• Tonno al naturale: <strong>160g</strong></li>
                                <li>• Pomodorini + Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pre-Workout (16:30)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Pane integrale: <strong>80g</strong></li>
                                <li>• Prosciutto crudo sgrassato: <strong>60g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena Post-WO (20:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Riso basmati: <strong>120g</strong></li>
                                <li>• Bistecca magra: <strong>180g</strong></li>
                                <li>• Peperoni + Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- GIOVEDI -->
                <div id="gio" class="day-content hidden">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-green-100 text-green-700 rounded-full text-xs font-bold uppercase tracking-wide">Riposo + Intermittent Fasting</span>
                    </div>
                    <div class="space-y-4">
                        <div class="bg-slate-100 p-4 rounded-xl border border-slate-200 text-center">
                            <i class="fas fa-coffee text-slate-400 text-2xl mb-2"></i>
                            <h3 class="font-bold text-slate-700">Mattina: Digiuno</h3>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (Rottura - 13:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Orata al cartoccio: <strong>200g</strong></li>
                                <li>• Farro: <strong>80g</strong></li>
                                <li>• Finocchi + Olive 30g + Olio EVO: <strong>15g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Spuntino (17:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Fiocchi di latte: <strong>150g</strong></li>
                                <li>• Mandorle: <strong>20g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena (20:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Spezzatino di tacchino: <strong>200g</strong></li>
                                <li>• Funghi</li>
                                <li>• Pane integrale: <strong>40g</strong></li>
                                <li>• Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- VENERDI -->
                <div id="ven" class="day-content hidden">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-red-100 text-red-700 rounded-full text-xs font-bold uppercase tracking-wide">Allenamento Legs (Hard)</span>
                    </div>
                    <div class="space-y-4">
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-yellow-400"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Colazione (08:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Pancake: <strong>80g Avena, 1 uovo, 100g albumi</strong></li>
                                <li>• Sciroppo d'acero: <strong>15g</strong></li>
                                <li>• Frutti di bosco: <strong>50g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (13:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Gnocchi di patate: <strong>200g</strong></li>
                                <li>• Ragù magro: <strong>150g</strong></li>
                                <li>• Parmigiano: <strong>10g</strong> + Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pre-Workout (16:30)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Yogurt Greco 0%: <strong>170g</strong></li>
                                <li>• Miele</li>
                                <li>• Banana: <strong>1</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena Post-WO (20:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Riso bianco: <strong>120g</strong></li>
                                <li>• Pollo al curry: <strong>200g</strong></li>
                                <li>• Verdure miste + Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- SABATO -->
                <div id="sab" class="day-content hidden">
                    <div class="mb-4 flex items-center gap-2">
                        <span class="px-3 py-1 bg-orange-100 text-orange-700 rounded-full text-xs font-bold uppercase tracking-wide">Riposo Attivo (Low Carb)</span>
                    </div>
                    <div class="space-y-4">
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-yellow-400"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Colazione (08:30)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Uova strapazzate: <strong>3</strong></li>
                                <li>• Spinaci</li>
                                <li>• Avocado: <strong>50g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-green-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Pranzo (13:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Gamberetti: <strong>150g</strong> in insalatona</li>
                                <li>• Pane di segale: <strong>40g</strong></li>
                                <li>• Olio EVO: <strong>15g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Spuntino (17:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Yogurt Greco 0%: <strong>170g</strong></li>
                                <li>• Noci: <strong>20g</strong></li>
                            </ul>
                        </div>
                        <div class="meal-card bg-white p-4 rounded-xl border border-slate-200 shadow-sm relative overflow-hidden">
                            <div class="absolute left-0 top-0 bottom-0 w-1 bg-indigo-600"></div>
                            <h3 class="font-bold text-slate-800 text-lg mb-1">Cena (20:00)</h3>
                            <ul class="text-slate-700 space-y-1">
                                <li>• Pesce spada: <strong>200g</strong></li>
                                <li>• Melanzane e peperoni grigliati</li>
                                <li>• Olio EVO: <strong>10g</strong></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- DOMENICA -->
                <div id="dom" class="day-content hidden">
                    <div class="text-center py-8">
                        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 inline-block">
                            <i class="fas fa-utensils text-yellow-500 text-4xl mb-4"></i>
                            <h2 class="text-2xl font-bold text-slate-800 mb-2">Domenica</h2>
                            <p class="text-slate-600 mb-4">Segui lo schema di un giorno di riposo (es. Sabato) a Colazione e Pranzo.</p>
                            <div class="bg-yellow-50 text-yellow-800 p-4 rounded-xl font-bold border border-yellow-200">
                                CENA LIBERA <br><span class="text-sm font-normal">Goditela con moderazione!</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>

        <!-- CONTENT 2: SUBSTITUTIONS (YOGURT) -->
        <div id="yogurt" class="tab-content">
            <div class="bg-blue-600 text-white p-6 rounded-xl mb-6 shadow-lg">
                <h2 class="text-xl font-bold mb-2">Alternative allo Yogurt Greco 0%</h2>
                <p class="text-blue-100">Lo yogurt greco è scelto per proteine alte e zero grassi. Ecco come sostituirlo mantenendo i valori.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Top Alternatives -->
                <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                    <h3 class="font-bold text-lg mb-4 text-slate-800 border-b pb-2">Le Migliori Alternative</h3>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <div class="bg-blue-100 p-2 rounded-lg text-blue-600 mr-3 mt-1"><i class="fas fa-cube"></i></div>
                            <div>
                                <span class="font-bold block">Skyr Islandese</span>
                                <span class="text-sm text-slate-600">Sostituzione 1:1 (200g per 200g). Denso e proteico.</span>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-green-100 p-2 rounded-lg text-green-600 mr-3 mt-1"><i class="fas fa-cheese"></i></div>
                            <div>
                                <span class="font-bold block">Fiocchi di Latte Magri</span>
                                <span class="text-sm text-slate-600">Sostituzione 1:1. Ottimi anche versione salata.</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Specific Meal Swaps -->
                <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                    <h3 class="font-bold text-lg mb-4 text-slate-800 border-b pb-2">Sostituzioni nei Pasti</h3>
                    
                    <div class="mb-4">
                        <span class="text-xs font-bold uppercase text-slate-400">Colazione (Lunedì)</span>
                        <p class="text-sm text-slate-700 mt-1">
                            Use <strong>30g Proteine in polvere</strong> mixate con acqua/latte mandorla per creare una crema da unire all'avena.
                        </p>
                    </div>

                    <div class="mb-4">
                        <span class="text-xs font-bold uppercase text-slate-400">Pre-Workout (Venerdì)</span>
                        <p class="text-sm text-slate-700 mt-1">
                            Usa <strong>200g di Albumi cotti</strong> (pancake) oppure <strong>25g Proteine Whey</strong> in acqua + banana.
                        </p>
                    </div>

                    <div>
                        <span class="text-xs font-bold uppercase text-slate-400">Spuntini (Sabato/Martedì)</span>
                        <p class="text-sm text-slate-700 mt-1">
                            <strong>80-100g Affettato magro</strong> (Fesa/Bresaola) + noci a parte.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- CONTENT 3: CARBS & GENERAL -->
        <div id="carbs" class="tab-content">
            <!-- Carb Guide -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
                <div class="bg-orange-50 p-6 rounded-xl border border-orange-100">
                    <h3 class="font-bold text-orange-800 mb-2 flex items-center"><i class="fas fa-hourglass-half mr-2"></i>Rilascio Lento (Fibre)</h3>
                    <p class="text-sm text-slate-600 mb-3">Usare a Colazione e nei pasti lontani dall'allenamento per sazietà ed energia stabile.</p>
                    <ul class="text-sm text-slate-800 font-medium space-y-1">
                        <li>• Avena</li>
                        <li>• Pasta/Pane Integrale</li>
                        <li>• Farro / Quinoa</li>
                        <li>• Patate Dolci</li>
                    </ul>
                </div>
                <div class="bg-yellow-50 p-6 rounded-xl border border-yellow-100">
                    <h3 class="font-bold text-yellow-800 mb-2 flex items-center"><i class="fas fa-bolt mr-2"></i>Rilascio Rapido</h3>
                    <p class="text-sm text-slate-600 mb-3">Usare Pre e Post Workout per digestione veloce e recupero immediato.</p>
                    <ul class="text-sm text-slate-800 font-medium space-y-1">
                        <li>• Riso Bianco / Basmati</li>
                        <li>• Gallette di Riso</li>
                        <li>• Patate Classiche / Gnocchi</li>
                        <li>• Banane / Miele</li>
                    </ul>
                </div>
            </div>

            <!-- General List -->
            <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                <h3 class="font-bold text-slate-800 mb-4">Lista Sostituzioni Generali</h3>
                <div class="space-y-3 text-sm">
                    <p><strong class="text-slate-900">Proteine (180-200g):</strong><br> Pollo ↔ Tacchino ↔ Manzo magro ↔ Merluzzo ↔ Salmone ↔ Tonno ↔ Orata ↔ Uova (3-4 intere).</p>
                    <hr class="border-slate-100">
                    <p><strong class="text-slate-900">Grassi Sani:</strong><br> Olio EVO ↔ Frutta secca (Noci/Mandorle) ↔ Avocado ↔ Olive.</p>
                    <hr class="border-slate-100">
                    <p><strong class="text-slate-900">Verdura:</strong><br> Illimitata, specialmente a foglia verde.</p>
                </div>
            </div>
        </div>

    </main>

    <script>
        // Logic for Switching Main Tabs
        function switchMainTab(tabId) {
            // Hide all tab contents
            document.querySelectorAll('.tab-content').forEach(el => {
                el.classList.remove('active');
            });
            // Remove active style from all main buttons
            const buttons = ['btn-calendar', 'btn-yogurt', 'btn-carbs'];
            buttons.forEach(id => {
                const btn = document.getElementById(id);
                btn.classList.remove('bg-blue-600', 'text-white', 'shadow');
                btn.classList.add('bg-white', 'text-slate-600');
            });

            // Show selected tab
            document.getElementById(tabId).classList.add('active');
            
            // Style selected button
            const activeBtn = document.getElementById('btn-' + tabId);
            activeBtn.classList.remove('bg-white', 'text-slate-600');
            activeBtn.classList.add('bg-blue-600', 'text-white', 'shadow');
        }

        // Logic for Switching Days in Calendar
        function openDay(dayId) {
            // Hide all days
            document.querySelectorAll('.day-content').forEach(el => {
                el.classList.add('hidden');
            });
            // Remove active class from buttons
            document.querySelectorAll('.day-btn').forEach(el => {
                el.classList.remove('active');
            });

            // Show selected day
            document.getElementById(dayId).classList.remove('hidden');
            // Add active class to clicked button (find button with onclick containing dayId)
            event.target.classList.add('active');
        }
    </script>
</body>
</html>
