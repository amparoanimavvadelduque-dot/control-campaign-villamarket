<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel de Gestión Villamarket - Navidad</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuente Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb;
        }
        .kpi-card {
            min-height: 120px;
        }
    </style>
</head>
<body>
    <div id="app" class="min-h-screen p-4 sm:p-8">
        <header class="bg-white shadow-xl rounded-xl p-6 mb-8">
            <h1 class="text-3xl font-bold text-center text-red-600 mb-2">Panel de Gestión: Venta y Premios</h1>
            <p class="text-center text-gray-600">Control de Tickets, Comercios y Stock de Premios (Campaña Villamarket)</p>
            <div class="text-center mt-4">
                <span id="auth-status" class="text-sm font-medium text-gray-500">Conectando...</span>
            </div>
        </header>

        <!-- KPI Dashboard (Totales Generales) -->
        <h2 class="text-2xl font-bold text-gray-800 mb-4">Totales de Campaña (Acumulado)</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
            <div class="kpi-card bg-red-600 text-white p-6 rounded-xl shadow-lg flex flex-col justify-center">
                <p class="text-sm font-medium opacity-80">Venta Total Registrada</p>
                <p id="kpi-sales" class="text-4xl font-bold mt-1">-- €</p>
            </div>
            <div class="kpi-card bg-white p-6 rounded-xl shadow-lg border border-gray-200 flex flex-col justify-center">
                <p class="text-sm font-medium text-gray-500">Tickets Registrados</p>
                <p id="kpi-tickets" class="text-4xl font-bold mt-1 text-red-600">--</p>
            </div>
            <div class="kpi-card bg-white p-6 rounded-xl shadow-lg border border-gray-200 flex flex-col justify-center">
                <p class="text-sm font-medium text-gray-500">Premios Entregados</p>
                <p id="kpi-delivered" class="text-4xl font-bold mt-1 text-red-600">--</p>
            </div>
        </div>

        <!-- Informe Diario (NUEVA SECCIÓN) -->
        <div class="bg-white p-6 rounded-xl shadow-lg mb-8">
            <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                <span class="mr-2">📅</span> Informe Diario
            </h2>
            <div class="flex flex-col sm:flex-row gap-4 mb-6 items-end">
                <div class="flex-grow">
                    <label for="date-input" class="block text-sm font-medium text-gray-700">Seleccionar Fecha</label>
                    <input type="date" id="date-input"
                           class="w-full p-3 border border-gray-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150" />
                </div>
                <button id="load-daily-report-button"
                        class="w-full sm:w-auto bg-blue-600 text-white font-semibold py-3 px-6 rounded-lg shadow-md hover:bg-blue-700 transition duration-150 disabled:bg-blue-400">
                    Cargar Informe
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div class="bg-gray-50 p-4 rounded-lg border border-gray-200">
                    <p class="text-sm font-medium text-gray-500">Venta del Día</p>
                    <p id="daily-sales" class="text-3xl font-bold mt-1 text-blue-600">0.00 €</p>
                </div>
                <div class="bg-gray-50 p-4 rounded-lg border border-gray-200">
                    <p class="text-sm font-medium text-gray-500">Tickets del Día</p>
                    <p id="daily-tickets-count" class="text-3xl font-bold mt-1 text-blue-600">0</p>
                </div>
            </div>

            <h3 class="text-lg font-semibold text-gray-700 mt-6 mb-3">Tickets Registrados el Día</h3>
            <div class="overflow-x-auto max-h-64">
                <table class="min-w-full divide-y divide-gray-200">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Hora</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Comercio</th>
                            <th class="px-3 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Monto (€)</th>
                        </tr>
                    </thead>
                    <tbody id="daily-tickets-list" class="bg-white divide-y divide-gray-200">
                        <!-- Tickets diarios se insertarán aquí -->
                        <tr><td colspan="3" class="px-3 py-4 text-center text-gray-500">Selecciona una fecha para ver los tickets.</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Formularios: Registrar Ticket y Entregar Premio -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
            <!-- Formulario para Registrar Ticket -->
            <div class="bg-white p-6 rounded-xl shadow-lg">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">🧾</span> Registrar Nuevo Ticket (>20€)
                </h2>
                <form id="add-ticket-form" class="space-y-4">
                    <div>
                        <label for="ticket-amount" class="block text-sm font-medium text-gray-700">Monto (€)</label>
                        <input type="number" id="ticket-amount" placeholder="Ej. 25.50" required min="20"
                               class="w-full p-3 border border-gray-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150" step="0.01" />
                    </div>
                    <div>
                        <label for="merchant-id" class="block text-sm font-medium text-gray-700">Comercio</label>
                        <select id="merchant-id" required
                                class="w-full p-3 border border-gray-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150">
                            <!-- Opciones se llenarán con JS -->
                        </select>
                    </div>
                    <button type="submit" id="add-ticket-button"
                            class="w-full bg-red-600 text-white font-semibold py-3 px-6 rounded-lg shadow-md hover:bg-red-700 transition duration-150 disabled:bg-red-400">
                        Registrar Ticket
                    </button>
                    <p id="ticket-message" class="text-sm mt-2"></p>
                </form>
            </div>

            <!-- Formulario para Entregar Premio -->
            <div class="bg-white p-6 rounded-xl shadow-lg">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">🎁</span> Entregar Premio (Canje)
                </h2>
                <form id="deliver-prize-form" class="space-y-4">
                    <div>
                        <label for="prize-name" class="block text-sm font-medium text-gray-700">Premio Entregado</label>
                        <select id="prize-name" required
                                class="w-full p-3 border border-gray-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150">
                            <!-- Opciones se llenarán con JS -->
                        </select>
                    </div>
                    <div>
                        <label for="prize-quantity" class="block text-sm font-medium text-gray-700">Cantidad</label>
                        <input type="number" id="prize-quantity" placeholder="1" required min="1" value="1"
                               class="w-full p-3 border border-gray-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150" />
                    </div>
                    <button type="submit" id="deliver-prize-button"
                            class="w-full bg-green-600 text-white font-semibold py-3 px-6 rounded-lg shadow-md hover:bg-green-700 transition duration-150 disabled:bg-green-400">
                        Confirmar Entrega
                    </button>
                    <p id="prize-message" class="text-sm mt-2"></p>
                </form>
            </div>
        </div>

        <!-- Ranking de Comercios y Stock de Premios -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- Ranking de Comercios -->
            <div class="bg-white p-6 rounded-xl shadow-lg">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">📊</span> Ranking de Comercios (Venta)
                </h2>
                <div class="overflow-x-auto">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Comercio</th>
                                <th class="px-3 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider">Tickets</th>
                                <th class="px-3 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Venta (€)</th>
                            </tr>
                        </thead>
                        <tbody id="merchant-ranking-list" class="bg-white divide-y divide-gray-200">
                            <tr id="ranking-loading"><td colspan="3" class="px-3 py-4 text-center text-gray-500">Cargando ranking...</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Stock de Premios -->
            <div class="bg-white p-6 rounded-xl shadow-lg">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">📦</span> Inventario de Premios
                </h2>
                <div class="overflow-x-auto">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Premio</th>
                                <th class="px-3 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Stock Inicial</th>
                                <th class="px-3 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Entregados</th>
                                <th class="px-3 py-3 text-right text-xs font-medium text-red-600 uppercase tracking-wider">Disponible</th>
                            </tr>
                        </thead>
                        <tbody id="prize-inventory-list" class="bg-white divide-y divide-gray-200">
                            <tr id="inventory-loading"><td colspan="4" class="px-3 py-4 text-center text-gray-500">Cargando inventario...</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

    </div>

    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        // Se elimina 'enablePersistence' de la importación para evitar el SyntaxError
        import { getFirestore, doc, setDoc, onSnapshot, collection, query, updateDoc, increment, runTransaction, getDoc, setLogLevel, addDoc, where, orderBy, limit, getDocs } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";


        // --- CONFIGURACIÓN E INICIALIZACIÓN ---

        // Globales de Canvas
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'villamarket-default';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let db;
        let auth;
        let summaryDocRef;
        let ticketsCollectionRef;
        let isAuthReady = false;

        // Data fija para la campaña (AJUSTADO CON LOS 37 COMERCIOS DE VILLANUEVA DEL DUQUE)
        const MERCHANTS = [
            { id: 'bar_restaurante_la_pachanga', name: 'BAR - RESTAURANTE LA PACHANGA' },
            { id: 'bar_el_oasis', name: 'BAR EL OASIS' },
            { id: 'bar_restaurante_la_ponderosa', name: 'BAR - RESTAURANTE LA PONDEROSA' },
            { id: 'bar_el_pastor', name: 'BAR EL PASTOR' },
            { id: 'bar_el_rancho_grande', name: 'BAR EL RANCHO GRANDE' },
            { id: 'bar_la_caseta', name: 'BAR LA CASETA' },
            { id: 'materiales_de_francisco_jose_romero_serrano', name: 'MATERIALES DE FRANCISCO JOSÉ ROMERO SERRANO' },
            { id: 'muebles_y_carpinteria_alegre', name: 'MUEBLES Y CARPINTERÍA ALEGRE' },
            { id: 'carpinteria_luis_reyes_navas_izquierdo', name: 'CARPINTERÍA LUIS REYES NAVAS IZQUIERDO' },
            { id: 'carpinteria_madera_aluminio_hierro_y_metal_jose_navas_medina', name: 'CARPINTERÍA MADERA ALUMINIO HIERRO Y METAL JOSÉ NAVAS MEDINA' },
            { id: 'alopmoy_antonio_lopez_moya_aluminio_y_carpinteria_metalica', name: 'ALOPMOY ANTONIO LÓPEZ MOYA ALUMINIO Y CARPINTERÍA METÁLICA' },
            { id: 'jose_juan_navas_rubio_montador', name: 'JOSÉ JUAN NAVAS RUBIO (MONTADOR)' },
            { id: 'ferreteria_los_caballero', name: 'FERRETERÍA LOS CABALLERO' },
            { id: 'farmacia_lda_maria_dolores_fernandez_torralbo', name: 'FARMACIA LDA. MARÍA DOLORES FERNÁNDEZ TORRALBO' },
            { id: 'english_academy_soul_hug', name: 'ENGLISH ACADEMY SOUL HUG' },
            { id: 'ibersur_productos_carnicos_y_bebidas', name: 'IBERSUR PRODUCTOS CÁRNICOS Y BEBIDAS' },
            { id: 'olivarera_nuestra_senora_de_guia', name: 'OLIVARERA NUESTRA SEÑORA DE GUÍA' },
            { id: 'casa_moises', name: 'CASA MOISÉS' },
            { id: 'bazar_natalia', name: 'BAZAR NATALIA' },
            { id: 'supermercado_d_alsara', name: 'SUPERMERCADO D ’ ALSARA' },
            { id: 'supermercado_marisila', name: 'SUPERMERCADO MARISILA' },
            { id: 'supermercado_coviran', name: 'SUPERMERCADO COVIRAN' },
            { id: 'supermercado_jose_caballero', name: 'SUPERMERCADO JOSÉ CABALLERO' },
            { id: 'tienda_aurelio_lopez', name: 'TIENDA AURELIO LÓPEZ' },
            { id: 'jamones_blasco', name: 'JAMONES BLASCO' },
            { id: 'jesus_quebrajo_bebidas', name: 'JESÚS QUEBRAJO BEBIDAS' },
            { id: 'expendeduria_n2_villanueva_del_duque_estanco', name: 'EXPENDEDURÍA Nº2 VILLANUEVA DEL DUQUE (ESTANCO)' },
            { id: 'victoriano_romero_carpinteria_metalica', name: 'VICTORIANO ROMERO CARPINTERÍA METÁLICA' },
            { id: 'maria_isabel_gomez_salado_serigrafia_lego', name: 'MARÍA ISABEL GÓMEZ SALADO (SERIGRAFÍA LEGO)' },
            { id: 'tienda_agrocovap_monica_granados', name: 'TIENDA AGROCOVAP (MÓNICA GRANADOS)' },
            { id: 'silvia_personalizame', name: 'SILVIA PERSONALIZAMÉ' },
            { id: 'aljara_modas', name: 'ALJARA MODAS' },
            { id: 'centro_de_logopedia_y_psicologia_amanecer', name: 'CENTRO DE LOGOPEDIA Y PSICOLOGÍA AMANECER' },
            { id: 'almotex', name: 'ALMOTEX' },
            { id: 'tractomaquinaria_moreno_sl', name: 'TRACTOMAQUINARIA MORENO SL' },
            { id: 'taller_mecanico_antonio_delgado_quebrajo', name: 'TALLER MECÁNICO ANTONIO DELGADO QUEBRAJO' },
            { id: 'taller_mecanico_manuel_caballero_murillo', name: 'TALLER MECÁNICO MANUEL CABALLERO MURILLO' },
        ];
        
        // Stock y Premios (Basado en la colección de Tesoros)
        const PRIZES_STOCK = {
            'Bolsa Todar': 196,
            'Bolsa Nevera Presli': 196,
            'Bidon Bredix': 85,
            'Fiambrera Thadan': 91,
            'Bolsa Farus': 186,
        };

        // UI Elements
        const authStatus = document.getElementById('auth-status');
        const kpiSales = document.getElementById('kpi-sales');
        const kpiTickets = document.getElementById('kpi-tickets');
        const kpiDelivered = document.getElementById('kpi-delivered');
        const merchantSelect = document.getElementById('merchant-id');
        const prizeSelect = document.getElementById('prize-name');
        const ticketMessage = document.getElementById('ticket-message');
        const prizeMessage = document.getElementById('prize-message');
        const addTicketButton = document.getElementById('add-ticket-button');
        const deliverPrizeButton = document.getElementById('deliver-prize-button');
        const merchantRankingList = document.getElementById('merchant-ranking-list');
        const prizeInventoryList = document.getElementById('prize-inventory-list');
        // Nuevos elementos para el informe diario
        const dateInput = document.getElementById('date-input');
        const loadDailyReportButton = document.getElementById('load-daily-report-button');
        const dailySales = document.getElementById('daily-sales');
        const dailyTicketsCount = document.getElementById('daily-tickets-count');
        const dailyTicketsList = document.getElementById('daily-tickets-list');


        // Función de inicialización
        async function initializeFirebase() {
            if (!firebaseConfig) {
                console.error("Firebase config no está disponible.");
                authStatus.textContent = "Error: Configuración de Firebase no disponible.";
                alert("Error de configuración de Firebase. La aplicación no puede iniciarse.");
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);
                
                // --- 2. HABILITAR PERSISTENCIA OFFLINE ---
                // Se ha deshabilitado el bloque de persistencia sin conexión para solucionar el SyntaxError de 'enablePersistence'
                // try {
                //     await enablePersistence(db); 
                //     console.log("Firestore Persistence: Persistencia sin conexión habilitada con éxito.");
                // } catch (err) {
                //     console.error("Error al intentar habilitar la persistencia offline:", err);
                // }
                // --- FIN PERSISTENCIA OFFLINE ---


                summaryDocRef = doc(db, `artifacts/${appId}/public/data/summary`, 'current_status');
                ticketsCollectionRef = collection(db, `artifacts/${appId}/public/data/tickets`);
                setLogLevel('debug'); 

                authStatus.textContent = "Autenticando...";
                
                // 1. Autenticación
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
                
                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        isAuthReady = true;
                        authStatus.textContent = `Administrador: ${user.uid.substring(0, 8)}... (Conectado - Modo Online)`;
                        fillSelects();
                        loadDashboard();
                        // Establecer la fecha predeterminada a hoy
                        const today = new Date().toISOString().substring(0, 10);
                        dateInput.value = today;
                        loadDailyReport(today); // Cargar el informe de hoy al inicio
                    } else {
                        isAuthReady = false;
                        authStatus.textContent = "Esperando autenticación...";
                        alert("Error de autenticación. No se pudieron cargar los datos.");
                    }
                });

            } catch (error) {
                console.error("Error al inicializar Firebase:", error);
                authStatus.textContent = `Error de conexión: ${error.message}`;
                alert(`Error crítico al iniciar Firebase: ${error.message}`);
            }
        }

        // Rellenar los Selects con datos fijos
        function fillSelects() {
            // Rellenar Comercios
            merchantSelect.innerHTML = '<option value="" disabled selected>Selecciona un comercio</option>';
            MERCHANTS.forEach(m => {
                const option = document.createElement('option');
                option.value = m.id;
                option.textContent = m.name;
                merchantSelect.appendChild(option);
            });

            // Rellenar Premios
            prizeSelect.innerHTML = '<option value="" disabled selected>Selecciona un premio</option>';
            Object.keys(PRIZES_STOCK).forEach(prize => {
                const option = document.createElement('option');
                option.value = prize;
                option.textContent = prize;
                prizeSelect.appendChild(option);
            });
        }


        // --- CARGA DE DATOS Y RENDERING ---

        function formatCurrency(amount) {
            return new Intl.NumberFormat('es-ES', { style: 'currency', currency: 'EUR' }).format(amount);
        }

        async function initializeSummaryData(transaction) {
            const summary = {
                totalSales: 0,
                totalTickets: 0,
                totalDelivered: 0,
                prizeInventory: {},
                merchantSales: {}
            };
            
            // Inicializar stock de premios
            Object.entries(PRIZES_STOCK).forEach(([name, stock]) => {
                summary.prizeInventory[name] = { stock, delivered: 0 };
            });

            // Inicializar ventas de comercios
            MERCHANTS.forEach(m => {
                summary.merchantSales[m.id] = { name: m.name, sales: 0, tickets: 0 };
            });

            transaction.set(summaryDocRef, summary);
            console.log("Datos de resumen inicializados.");
            return summary;
        }


        function loadDashboard() {
            if (!isAuthReady) return;

            // onSnapshot funcionará en modo online
            onSnapshot(summaryDocRef, async (docSnap) => {
                let data;
                
                if (!docSnap.exists()) {
                    await runTransaction(db, async (transaction) => {
                        data = await initializeSummaryData(transaction);
                    });
                } else {
                    data = docSnap.data();
                }

                renderKPIs(data);
                renderRanking(data.merchantSales);
                renderInventory(data.prizeInventory);

            }, (error) => {
                console.error("Error en onSnapshot (Summary):", error);
            });
        }

        function renderKPIs(data) {
            kpiSales.textContent = formatCurrency(data.totalSales || 0);
            kpiTickets.textContent = data.totalTickets || 0;
            kpiDelivered.textContent = data.totalDelivered || 0;
        }

        function renderRanking(merchantSales) {
            merchantRankingList.innerHTML = '';
            
            const salesArray = Object.values(merchantSales || {}).sort((a, b) => b.sales - a.sales);
            
            if (salesArray.length === 0) {
                merchantRankingList.innerHTML = '<tr><td colspan="3" class="px-3 py-4 text-center text-gray-500">Sin datos de ventas.</td></tr>';
                return;
            }

            salesArray.forEach(m => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td class="px-3 py-2 whitespace-nowrap text-sm font-medium text-gray-900">${m.name}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-center text-sm">${m.tickets}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-right text-sm font-semibold">${formatCurrency(m.sales)}</td>
                `;
                merchantRankingList.appendChild(row);
            });
        }

        function renderInventory(prizeInventory) {
            prizeInventoryList.innerHTML = '';
            
            const inventoryArray = Object.entries(prizeInventory || {});
            
            if (inventoryArray.length === 0) {
                prizeInventoryList.innerHTML = '<tr><td colspan="4" class="px-3 py-4 text-center text-gray-500">Sin datos de inventario.</td></tr>';
                return;
            }

            inventoryArray.forEach(([name, data]) => {
                const available = data.stock - data.delivered;
                const availableClass = available < 10 ? 'font-bold text-red-600' : 'text-gray-900';
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td class="px-3 py-2 whitespace-nowrap text-sm font-medium text-gray-900">${name}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-right text-sm">${data.stock}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-right text-sm">${data.delivered}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-right text-sm ${availableClass}">${available}</td>
                `;
                prizeInventoryList.appendChild(row);
            });
        }


        // --- FUNCIONES DE INFORME DIARIO ---

        loadDailyReportButton.addEventListener('click', () => {
            const selectedDate = dateInput.value;
            if (selectedDate) {
                loadDailyReport(selectedDate);
            }
        });

        async function loadDailyReport(date) {
            dailySales.textContent = '...';
            dailyTicketsCount.textContent = '...';
            dailyTicketsList.innerHTML = '<tr><td colspan="3" class="px-3 py-4 text-center text-gray-500">Cargando tickets...</td></tr>';
            loadDailyReportButton.disabled = true;

            if (!isAuthReady || !db) {
                dailyTicketsList.innerHTML = '<tr><td colspan="3" class="px-3 py-4 text-center text-red-500">Error: Conexión no establecida. Por favor, espere.</td></tr>';
                loadDailyReportButton.disabled = false;
                return;
            }

            try {
                // Consultar tickets para la fecha seleccionada.
                const q = query(
                    ticketsCollectionRef,
                    where('date', '==', date)
                );
                
                const querySnapshot = await getDocs(q);
                let totalDailySales = 0;
                const tickets = [];

                querySnapshot.forEach((doc) => {
                    const data = doc.data();
                    totalDailySales += data.amount;
                    tickets.push(data);
                });

                // Renderizar KPIs y Lista
                dailySales.textContent = formatCurrency(totalDailySales);
                dailyTicketsCount.textContent = tickets.length;
                renderDailyTickets(tickets);

            } catch (error) {
                console.error("Error al cargar informe diario:", error);
                dailyTicketsList.innerHTML = `<tr><td colspan="3" class="px-3 py-4 text-center text-red-500">Error al consultar datos diarios: ${error.message}</td></tr>`;
            } finally {
                loadDailyReportButton.disabled = false;
            }
        }

        function renderDailyTickets(tickets) {
            dailyTicketsList.innerHTML = '';
            
            if (tickets.length === 0) {
                dailyTicketsList.innerHTML = '<tr><td colspan="3" class="px-3 py-4 text-center text-gray-500">No hay tickets registrados en esta fecha.</td></tr>';
                return;
            }

            // Ordenar tickets por hora de registro (descendente)
            tickets.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

            tickets.forEach(ticket => {
                const time = new Date(ticket.timestamp).toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' });
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td class="px-3 py-2 whitespace-nowrap text-sm text-gray-500">${time}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-sm font-medium text-gray-900">${ticket.merchantName}</td>
                    <td class="px-3 py-2 whitespace-nowrap text-right text-sm font-semibold">${formatCurrency(ticket.amount)}</td>
                `;
                dailyTicketsList.appendChild(row);
            });
        }


        // --- FUNCIONES DE REGISTRO (TRANSACCIONES) ---

        // 1. Registrar un Ticket de Venta
        document.getElementById('add-ticket-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            // GUARD CLAUSE: Verificar conexión antes de proceder
            if (!isAuthReady || !db) {
                ticketMessage.textContent = 'ERROR: El sistema no está conectado. Por favor, espere a que aparezca "Conectado" en la cabecera.';
                ticketMessage.className = 'text-sm mt-2 text-red-600';
                return;
            }

            const amount = parseFloat(document.getElementById('ticket-amount').value);
            const merchantId = document.getElementById('merchant-id').value;
            const merchantName = merchantSelect.options[merchantSelect.selectedIndex].text;
            const timestamp = new Date().toISOString();
            const date = timestamp.substring(0, 10); // YYYY-MM-DD

            if (amount < 20) {
                ticketMessage.textContent = 'El monto debe ser igual o superior a 20 € para generar sello.';
                ticketMessage.className = 'text-sm mt-2 text-yellow-600';
                return;
            }

            addTicketButton.disabled = true;
            addTicketButton.textContent = 'Procesando...';
            ticketMessage.textContent = '';

            try {
                // INICIO: Transacción atómica para KPIs agregados
                await runTransaction(db, async (transaction) => {
                    const docSnap = await transaction.get(summaryDocRef);
                    let data;

                    if (!docSnap.exists()) {
                        data = await initializeSummaryData(transaction);
                    } else {
                        data = docSnap.data();
                    }

                    // Actualizar KPIs generales
                    const newTotalSales = (data.totalSales || 0) + amount;
                    const newTotalTickets = (data.totalTickets || 0) + 1;

                    // Actualizar Merchant Ranking
                    const salesData = data.merchantSales[merchantId] || { name: merchantName, sales: 0, tickets: 0 };
                    salesData.sales += amount;
                    salesData.tickets += 1;
                    data.merchantSales[merchantId] = salesData;

                    // Persistir la transacción (solo KPIs)
                    transaction.update(summaryDocRef, {
                        totalSales: newTotalSales,
                        totalTickets: newTotalTickets,
                        merchantSales: data.merchantSales 
                    });
                });
                // FIN: Transacción atómica

                // SEGUNDO PASO: Registro del ticket individual
                await addDoc(ticketsCollectionRef, {
                    timestamp: timestamp,
                    date: date,
                    amount: amount,
                    merchantId: merchantId,
                    merchantName: merchantName
                });

                // Actualizar el informe diario si la fecha seleccionada es hoy
                if (dateInput.value === date) {
                    loadDailyReport(date);
                }
                
                ticketMessage.textContent = `Ticket de ${formatCurrency(amount)} registrado con éxito para ${merchantName}.`;
                ticketMessage.className = 'text-sm mt-2 text-green-600';
                document.getElementById('ticket-amount').value = '';

            } catch (error) {
                console.error("Error al registrar ticket:", error);
                // Si falla, es probable que la transacción se haya revertido
                ticketMessage.textContent = `Error de registro: ${error.message}. La transacción no se completó.`;
                ticketMessage.className = 'text-sm mt-2 text-red-600';
            } finally {
                addTicketButton.disabled = false;
                addTicketButton.textContent = 'Registrar Ticket';
            }
        });

        // 2. Entregar un Premio
        document.getElementById('deliver-prize-form').addEventListener('submit', async (e) => {
            e.preventDefault();

            // GUARD CLAUSE: Verificar conexión antes de proceder
            if (!isAuthReady || !db) {
                prizeMessage.textContent = 'ERROR: El sistema no está conectado. Por favor, espere a que aparezca "Conectado" en la cabecera.';
                prizeMessage.className = 'text-sm mt-2 text-red-600';
                return;
            }
            
            const prizeName = document.getElementById('prize-name').value;
            const quantity = parseInt(document.getElementById('prize-quantity').value, 10);

            if (quantity <= 0) {
                prizeMessage.textContent = 'La cantidad debe ser positiva.';
                prizeMessage.className = 'text-sm mt-2 text-yellow-600';
                return;
            }

            deliverPrizeButton.disabled = true;
            deliverPrizeButton.textContent = 'Confirmando...';
            prizeMessage.textContent = '';

            try {
                await runTransaction(db, async (transaction) => {
                    const docSnap = await transaction.get(summaryDocRef);
                    let data;

                    if (!docSnap.exists()) {
                        throw new Error("Datos de resumen no inicializados. Intente recargar.");
                    } else {
                        data = docSnap.data();
                    }

                    const prizeData = data.prizeInventory[prizeName];
                    if (!prizeData) {
                        throw new Error(`Premio "${prizeName}" no encontrado en inventario.`);
                    }

                    const newDelivered = (prizeData.delivered || 0) + quantity;
                    const available = prizeData.stock - newDelivered;

                    if (available < 0) {
                        throw new Error(`¡Stock insuficiente! Quedan solo ${prizeData.stock - prizeData.delivered} unidades.`);
                    }

                    // Actualizar Inventario
                    prizeData.delivered = newDelivered;
                    data.prizeInventory[prizeName] = prizeData;

                    // Actualizar KPI total entregado
                    const newTotalDelivered = (data.totalDelivered || 0) + quantity;

                    // Persistir la transacción
                    transaction.update(summaryDocRef, {
                        totalDelivered: newTotalDelivered,
                        prizeInventory: data.prizeInventory 
                    });
                });
                
                prizeMessage.textContent = `Entrega de ${quantity} x ${prizeName} registrada con éxito.`;
                prizeMessage.className = 'text-sm mt-2 text-green-600';
                document.getElementById('prize-quantity').value = 1;

            } catch (error) {
                console.error("Error al entregar premio:", error);
                prizeMessage.textContent = `Error de entrega: ${error.message}. La transacción no se completó.`;
                prizeMessage.className = 'text-sm mt-2 text-red-600';
            } finally {
                deliverPrizeButton.disabled = false;
                deliverPrizeButton.textContent = 'Confirmar Entrega';
            }
        });


        // Iniciar la aplicación
        initializeFirebase();
    </script>
</body>
</html>
