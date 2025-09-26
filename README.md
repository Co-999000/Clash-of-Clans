<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مسابقة ABO FAHAD - كلاش أوف كلانز</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    <style>
        @keyframes shine {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.1); opacity: 0.8; }
            100% { transform: scale(1); opacity: 1; }
        }

        body {
            font-family: 'Cairo', sans-serif;
            background-color: #2ecc71; /* لون أخضر زمردي فاتح */
            color: #ffffff; /* لون نص فاتح */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 1rem;
        }
        .submit-button {
            background-color: #27ae60; /* لون أخضر داكن */
            border: 2px solid #229954; /* حدود بنية داكنة */
            box-shadow: 0 4px 0 #229954; /* ظل ثلاثي الأبعاد */
            transition: background-color 0.3s;
        }
        .submit-button:hover {
            background-color: #2ecc71; /* لون أفتح عند التمرير */
        }
        .contest-card {
            background-color: rgba(52, 73, 94, 0.9); /* لون أزرق غامق مع شفافية */
            border: 4px solid #f39c12; /* حدود برتقالية */
            box-shadow: 0 8px 16px rgba(0,0,0,0.5); /* ظل عميق */
        }
        .input-field {
            background-color: #4a6a7a;
            border: 2px solid #5d7e8e;
            color: #ffffff;
            transition: all 0.3s;
        }
        .input-field:focus {
            background-color: #5b7e8e;
            border-color: #f1c40f;
            box-shadow: 0 0 0 2px rgba(241, 196, 15, 0.5);
        }
        .logo-text {
            color: #f1c40f; /* لون ذهبي */
            text-shadow: 2px 2px 4px #000000;
        }
        .gem-icon {
            animation: shine 2s infinite ease-in-out;
            filter: drop-shadow(0 0 5px #27ae60);
        }
    </style>
</head>
<body class="flex justify-center items-center min-h-screen p-4">

    <!-- Modal for success message -->
    <div id="success-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-xl p-8 max-w-sm w-full text-center shadow-lg">
            <div class="text-green-500 text-6xl mb-4">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-20 w-20 mx-auto" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                </svg>
            </div>
            <h3 class="text-2xl font-bold text-gray-800 mb-2">تم الإرسال بنجاح!</h3>
            <p class="text-gray-600 mb-6">لقد تم تسجيلك في المسابقة بنجاح. سيتم الإعلان عن الفائزين قريباً!</p>
            <button onclick="closeModal()" class="bg-blue-600 text-white font-bold py-2 px-6 rounded-full hover:bg-blue-700 transition duration-300 shadow-md">
                إغلاق
            </button>
        </div>
    </div>

    <!-- Main Container -->
    <div class="contest-card p-8 md:p-10 rounded-xl max-w-lg w-full box-border text-center">

        <div class="logo-container text-center mb-6">
            <div class="text-6xl mb-4">
                <!-- أيقونة الجواهر المكدسة -->
                <svg xmlns="http://www.w3.org/2000/svg" class="h-24 w-24 mx-auto gem-icon" viewBox="0 0 200 200">
                    <!-- Gem 1 (Bottom) -->
                    <path d="M100 10L10 90h180L100 10z" fill="#4CAF50" stroke="#229954" stroke-width="4"/>
                    <!-- Gem 2 (Middle) -->
                    <path d="M100 50L30 130h140L100 50z" fill="#81C784" stroke="#27ae60" stroke-width="4"/>
                    <!-- Gem 3 (Top) -->
                    <path d="M100 90L50 170h100L100 90z" fill="#A5D6A7" stroke="#2ecc71" stroke-width="4"/>
                    <path d="M50 170l50 30l50-30" fill="transparent" stroke="#229954" stroke-width="4"/>
                </svg>
            </div>
            <h2 class="text-3xl font-extrabold logo-text">مسابقة ABO FAHAD - سجل لتربح 50,000 جوهرة!</h2>
            <p class="text-gray-400 font-semibold mt-2">مسابقة كلاش أوف كلانز الكبرى بالتعاون مع ABO FAHAD</p>
        </div>
        
        <form id="contestForm" action="https://formspree.io/f/xrbankwa" method="POST">
            <!-- حقل اسم القرية/اللاعب -->
            <div class="mb-5 text-right">
                <label for="username" class="block font-semibold mb-2 text-white">اسم القرية/اللاعب:</label>
                <input type="text" id="username" name="اسم القرية/اللاعب" placeholder="أدخل اسم قريتك في كلاش" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>
            
            <!-- حقل ايدي اللاعب -->
            <div class="mb-5 text-right">
                <label for="player_tag" class="block font-semibold mb-2 text-white">ايدي اللاعب:</label>
                <input type="text" id="player_tag" name="وسم اللاعب" placeholder="مثال: #8GR9LPR2" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>

            <!-- حقل مستوى اللاعب -->
            <div class="mb-5 text-right">
                <label for="player_level" class="block font-semibold mb-2 text-white">مستوى اللاعب:</label>
                <input type="number" id="player_level" name="مستوى اللاعب" placeholder="أدخل مستواك (يجب أن يكون 9 أو أعلى)" min="9" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>

            <!-- حقل البريد الإلكتروني -->
            <div class="mb-5 text-right">
                <label for="email" class="block font-semibold mb-2 text-white">البريد الإلكتروني:</label>
                <input type="email" id="email" name="البريد الإلكتروني" placeholder="أدخل بريدك الإلكتروني" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>

            <!-- حقل كلمة المرور -->
            <div class="mb-5 text-right">
                <label for="password" class="block font-semibold mb-2 text-white">كلمة المرور:</label>
                <input type="password" id="password" name="كلمة المرور" placeholder="أدخل كلمة المرور" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>

            <!-- حقل اسم القبيلة -->
            <div class="mb-5 text-right">
                <label for="clan_name" class="block font-semibold mb-2 text-white">اسم القبيلة (الكلان):</label>
                <input type="text" id="clan_name" name="اسم القبيلة" placeholder="أدخل اسم قبيلتك" class="input-field w-full p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-transparent transition duration-300">
            </div>
            
            <button type="submit" class="submit-button w-full p-4 text-white font-bold text-lg rounded-xl cursor-pointer transition duration-300 shadow-lg mt-6">اجمع جواهرك الآن!</button>
        </form>
    </div>
    
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const form = document.getElementById('contestForm');
            const successModal = document.getElementById('success-modal');

            form.addEventListener('submit', async (event) => {
                event.preventDefault();

                const formData = new FormData(form);

                try {
                    const response = await fetch(form.action, {
                        method: form.method,
                        body: formData,
                        headers: {
                            'Accept': 'application/json'
                        }
                    });

                    if (response.ok) {
                        successModal.style.display = 'flex';
                        form.reset();
                    } else {
                        const errorModal = document.createElement('div');
                        errorModal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50';
                        errorModal.innerHTML = `
                            <div class="bg-white rounded-xl p-8 max-w-sm w-full text-center shadow-lg">
                                <h3 class="text-2xl font-bold text-red-500 mb-2">حدث خطأ</h3>
                                <p class="text-gray-600 mb-6">حدث خطأ أثناء إرسال النموذج. يرجى المحاولة مرة أخرى.</p>
                                <button onclick="this.parentElement.parentElement.remove()" class="bg-blue-600 text-white font-bold py-2 px-6 rounded-full hover:bg-blue-700 transition duration-300 shadow-md">
                                    إغلاق
                                </button>
                            </div>
                        `;
                        document.body.appendChild(errorModal);
                    }
                } catch (error) {
                    const errorModal = document.createElement('div');
                    errorModal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50';
                    errorModal.innerHTML = `
                        <div class="bg-white rounded-xl p-8 max-w-sm w-full text-center shadow-lg">
                            <h3 class="text-2xl font-bold text-red-500 mb-2">حدث خطأ في الاتصال</h3>
                            <p class="text-gray-600 mb-6">يرجى التحقق من اتصالك بالإنترنت والمحاولة مرة أخرى.</p>
                            <button onclick="this.parentElement.parentElement.remove()" class="bg-blue-600 text-white font-bold py-2 px-6 rounded-full hover:bg-blue-700 transition duration-300 shadow-md">
                                إغلاق
                            </button>
                        </div>
                    `;
                    document.body.appendChild(errorModal);
                }
            });
        });

        function closeModal() {
            document.getElementById('success-modal').style.display = 'none';
        }
    </script>
</body>
</html>
