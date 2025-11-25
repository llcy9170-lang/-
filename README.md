<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAFE POCKET</title>
    <!-- Tailwind CSS CDN --><script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter Font --><link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #e0f2f1; /* Light Green background */
        }
        /* Custom scrollbar style for the list */
        .custom-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background-color: #a7d9d5; /* Greenish grey */
            border-radius: 3px;
        }
        .green-button {
            background-color: #0d9488; /* Teal 600 */
        }
        .green-button:hover {
            background-color: #0f766e; /* Teal 700 */
        }
        .focus-ring-green:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.4); /* Teal 600 with opacity */
        }
    </style>
</head>
<body>

    <div id="app" class="min-h-screen flex items-center justify-center p-4">
        <div class="w-full max-w-2xl bg-white rounded-xl shadow-2xl p-6 md:p-10 transition-all duration-300">
            <h1 class="text-4xl font-extrabold text-teal-800 mb-8 text-center">SAFE POCKET</h1>
            
            <!-- User ID Display (Mandatory for multi-user apps) --><div class="text-xs text-gray-500 mb-6 p-2 bg-teal-50 rounded-lg">
                <p class="font-semibold mb-1">사용자 ID (User ID):</p>
                <code id="userIdDisplay" class="break-all text-teal-700">인증 중...</code>
            </div>

            <!-- Display of the latest record --><div id="latestRecordDisplay" class="mb-8 p-6 bg-teal-100 border border-teal-200 rounded-lg shadow-md">
                <h2 class="text-xl font-bold text-teal-800 mb-4 flex items-center">
                    <svg class="w-6 h-6 mr-2 text-teal-600" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm-1-11a1 1 0 10-2 0v4a1 1 0 102 0V7zm3 1a1 1 0 100 2h-2a1 1 0 100 2h2a1 1 0 100 2H9a1 1 0 100 2h1a1 1 0 001-1V9a1 1 0 00-1-1h-1z" clip-rule="evenodd"></path></svg>
                    최근 기록
                </h2>
                <div id="latestRecordContent" class="text-gray-700 leading-relaxed">
                    <p class="text-center text-gray-600">불러오는 중...</p>
                    <!-- Latest record details will be inserted here --></div>
            </div>

            <!-- Form to input data --><form id="recordForm" class="space-y-4">
                
                <!-- 이름 (Name) --><div>
                    <label for="name" class="block text-sm font-medium text-gray-700 mb-1">이름</label>
                    <input type="text" id="name" name="name" required
                           placeholder="이름을 입력하세요"
                           class="w-full px-4 py-2 border border-gray-300 rounded-lg focus-ring-green transition duration-150">
                </div>

                <!-- 보호자 연락처 (Guardian Contact) --><div>
                    <label for="guardianContact" class="block text-sm font-medium text-gray-700 mb-1">보호자 연락처</label>
                    <input type="tel" id="guardianContact" name="guardianContact" required
                           placeholder="010-1234-5678 (숫자만 입력 가능)"
                           class="w-full px-4 py-2 border border-gray-300 rounded-lg focus-ring-green transition duration-150">
                </div>

                <!-- 혈액형 (Blood Type) --><div>
                    <label for="bloodType" class="block text-sm font-medium text-gray-700 mb-1">혈액형</label>
                    <select id="bloodType" name="bloodType" required
                            class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white focus-ring-green transition duration-150">
                        <option value="">선택하세요</option>
                        <option value="A+">A+</option>
                        <option value="A-">A-</option>
                        <option value="B+">B+</option>
                        <option value="B-">B-</option>
                        <option value="O+">O+</option>
                        <option value="O-">O-</option>
                        <option value="AB+">AB+</option>
                        <option value="AB-">AB-</option>
                        <option value="모름">모름</option>
                    </select>
                </div>

                <!-- 알레르기 정보 (Allergy Info) --><div>
                    <label for="allergyInfo" class="block text-sm font-medium text-gray-700 mb-1">알레르기 정보</label>
                    <textarea id="allergyInfo" name="allergyInfo" rows="3"
                              placeholder="예: 땅콩 알레르기, 특정 약물 알레르기 (없으면 '없음'으로 기재)"
                              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus-ring-green transition duration-150"></textarea>
                </div>

                <!-- 추가 사항 (Additional Notes) --><div>
                    <label for="additionalNotes" class="block text-sm font-medium text-gray-700 mb-1">추가 사항</label>
                    <textarea id="additionalNotes" name="additionalNotes" rows="3"
                              placeholder="기타 특이사항 (예: 복용 중인 약, 지병 등)"
                              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus-ring-green transition duration-150"></textarea>
                </div>

                <!-- Submit Button and Status Message --><div class="pt-2">
                    <button type="submit" id="submitButton"
                            class="w-full green-button text-white font-semibold py-2.5 rounded-lg hover:bg-teal-700 focus:outline-none focus:ring-4 focus:ring-teal-300 transition duration-300 transform active:scale-98">
                        새로운 정보 저장하기
                    </button>
                    <p id="statusMessage" class="mt-3 text-center text-sm font-medium h-5"></p>
                </div>
            </form>

            <!-- Stored Data List - Optional (can be hidden if only latest is needed) --><div class="mt-8 pt-4 border-t border-gray-200">
                <h2 class="text-xl font-semibold text-gray-800 mb-4">모든 기록</h2>
                <div id="recordsList" class="space-y-3 max-h-72 overflow-y-auto custom-scroll p-2 -m-2">
                    <p id="loadingMessage" class="text-center text-gray-500">데이터를 불러오는 중...</p>
                    <!-- Records will be dynamically inserted here --></div>
            </div>

        </div>
    </div>

    <!-- Firebase Script --><script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { 
            getFirestore, collection, addDoc, query, onSnapshot, orderBy, limit,
            serverTimestamp, setLogLevel 
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // IMPORTANT: Use setLogLevel('debug') for debugging Firestore issues
        setLogLevel('debug');

        // 1. Firebase Global Variables (Mandatory)
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let app;
        let db;
        let auth;
        let userId = null;
        let isAuthReady = false;

        // HTML Elements
        const recordForm = document.getElementById('recordForm');
        const statusMessage = document.getElementById('statusMessage');
        const submitButton = document.getElementById('submitButton');
        const recordsList = document.getElementById('recordsList'); // All records list
        const latestRecordDisplay = document.getElementById('latestRecordDisplay'); // Latest record container
        const latestRecordContent = document.getElementById('latestRecordContent'); // Content for latest record
        const userIdDisplay = document.getElementById('userIdDisplay');

        // Utility function for setting status messages
        function setStatus(message, isError = false) {
            statusMessage.textContent = message;
            statusMessage.className = `mt-3 text-center text-sm font-medium h-5 ${isError ? 'text-red-600' : 'text-teal-600'}`;
            if (!isError) {
                setTimeout(() => statusMessage.textContent = '', 3000);
            }
        }

        // 2. Firebase Initialization and Authentication
        async function initializeFirebase() {
            try {
                // Initialize App
                if (Object.keys(firebaseConfig).length > 0) {
                    app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);
                } else {
                    console.error("Firebase config is missing or invalid.");
                    return;
                }

                // Authentication Listener
                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        userId = user.uid;
                        userIdDisplay.textContent = userId;
                        isAuthReady = true;
                        console.log("Authentication successful. User ID:", userId);
                        setupRealtimeListeners(); // Start listening for data after auth
                    } else {
                        userId = null;
                        userIdDisplay.textContent = '로그인 필요';
                        isAuthReady = true;
                        console.log("No user signed in. Ready for anonymous sign-in.");
                    }
                });

                // Sign in using custom token or anonymously
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }

            } catch (error) {
                console.error("Firebase Initialization or Authentication Error:", error);
                userIdDisplay.textContent = `인증 오류: ${error.message}`;
                setStatus("앱 초기화 중 오류가 발생했습니다.", true);
            }
        }

        // 3. Data Saving Function
        async function saveRecord(recordData) {
            if (!isAuthReady || !userId) {
                setStatus("인증 상태를 확인 중입니다. 잠시 후 다시 시도해 주세요.", true);
                return;
            }

            // Define the private collection path
            const recordsCollectionPath = `artifacts/${appId}/users/${userId}/medical_records`;
            const recordsCollection = collection(db, recordsCollectionPath);

            submitButton.disabled = true;
            submitButton.textContent = '저장 중...';

            try {
                await addDoc(recordsCollection, {
                    ...recordData,
                    timestamp: serverTimestamp() // Add server timestamp
                });

                setStatus("정보가 성공적으로 저장되었습니다!");
                recordForm.reset(); // Clear the form
            } catch (e) {
                console.error("Error adding document: ", e);
                setStatus(`저장 오류: ${e.message}`, true);
            } finally {
                submitButton.disabled = false;
                submitButton.textContent = '새로운 정보 저장하기';
            }
        }

        // 4. Real-time Data Listeners
        function setupRealtimeListeners() {
            if (!isAuthReady || !userId) {
                return; 
            }

            const recordsCollectionPath = `artifacts/${appId}/users/${userId}/medical_records`;
            const recordsCollection = collection(db, recordsCollectionPath);

            // Listener for all records (for the '모든 기록' section)
            const allRecordsQuery = query(recordsCollection, orderBy("timestamp", "desc"));
            onSnapshot(allRecordsQuery, (snapshot) => {
                const records = [];
                snapshot.forEach((doc) => {
                    records.push({ id: doc.id, ...doc.data() });
                });
                renderRecords(records); // Render all records
            }, (error) => {
                console.error("Error listening to all records: ", error);
                recordsList.innerHTML = `<p class="text-center text-red-500">데이터를 불러오는 데 실패했습니다: ${error.message}</p>`;
            });

            // Listener for the latest record (for the '최근 기록' section)
            const latestRecordQuery = query(recordsCollection, orderBy("timestamp", "desc"), limit(1));
            onSnapshot(latestRecordQuery, (snapshot) => {
                if (!snapshot.empty) {
                    const latestRecord = snapshot.docs[0].data();
                    renderLatestRecord(latestRecord); // Render the latest record
                } else {
                    latestRecordContent.innerHTML = `<p class="text-center text-gray-600">아직 저장된 기록이 없습니다.</p>`;
                }
            }, (error) => {
                console.error("Error listening to latest record: ", error);
                latestRecordContent.innerHTML = `<p class="text-center text-red-500">최신 기록을 불러오는 데 실패했습니다: ${error.message}</p>`;
            });
        }

        // 5. Data Rendering Function for all records
        function renderRecords(records) {
            recordsList.innerHTML = ''; // Clear existing list

            if (records.length === 0) {
                recordsList.innerHTML = '<p class="text-center text-gray-500 py-4">아직 저장된 기록이 없습니다.</p>';
                return;
            }

            records.forEach(record => {
                const timestamp = record.timestamp ? new Date(record.timestamp.seconds * 1000).toLocaleString('ko-KR', {
                    year: 'numeric', month: '2-digit', day: '2-digit', 
                    hour: '2-digit', minute: '2-digit'
                }) : '날짜 정보 없음';

                const recordItem = document.createElement('div');
                recordItem.className = 'bg-gray-50 p-4 rounded-xl border border-gray-200 hover:bg-gray-100 transition duration-150';
                recordItem.innerHTML = `
                    <p class="text-sm text-gray-400 mb-1">${timestamp}</p>
                    <div class="font-semibold text-lg text-teal-800">${record.name}</div>
                    <p class="text-gray-700">보호자: ${record.guardianContact}</p>
                    <p class="text-gray-700">혈액형: ${record.bloodType}</p>
                    <p class="text-gray-700">알레르기: ${record.allergyInfo || '없음'}</p>
                    <p class="text-gray-700">추가사항: ${record.additionalNotes || '없음'}</p>
                `;
                recordsList.appendChild(recordItem);
            });
        }

        // 6. Data Rendering Function for the latest record
        function renderLatestRecord(record) {
            const timestamp = record.timestamp ? new Date(record.timestamp.seconds * 1000).toLocaleString('ko-KR', {
                year: 'numeric', month: '2-digit', day: '2-digit', 
                hour: '2-digit', minute: '2-digit'
            }) : '날짜 정보 없음';

            latestRecordContent.innerHTML = `
                <p class="text-sm text-gray-500 mb-2">${timestamp}</p>
                <div class="font-bold text-2xl text-teal-800 mb-2">${record.name}</div>
                <p class="text-lg text-gray-700 mb-1"><span class="font-semibold text-teal-700">보호자 연락처:</span> ${record.guardianContact}</p>
                <p class="text-lg text-gray-700 mb-1"><span class="font-semibold text-teal-700">혈액형:</span> ${record.bloodType}</p>
                <p class="text-lg text-gray-700 mb-1"><span class="font-semibold text-teal-700">알레르기 정보:</span> ${record.allergyInfo || '없음'}</p>
                <p class="text-lg text-gray-700"><span class="font-semibold text-teal-700">추가 사항:</span> ${record.additionalNotes || '없음'}</p>
            `;
        }

        // 7. Form Submission Handler
        recordForm.addEventListener('submit', (e) => {
            e.preventDefault();

            const name = document.getElementById('name').value.trim();
            const guardianContact = document.getElementById('guardianContact').value.trim().replace(/[^0-9]/g, ''); // 숫자만 남기기
            const bloodType = document.getElementById('bloodType').value;
            const allergyInfo = document.getElementById('allergyInfo').value.trim();
            const additionalNotes = document.getElementById('additionalNotes').value.trim();

            if (name && guardianContact && bloodType) { // Required fields
                const recordData = {
                    name: name,
                    guardianContact: guardianContact,
                    bloodType: bloodType,
                    allergyInfo: allergyInfo,
                    additionalNotes: additionalNotes,
                };
                saveRecord(recordData);
            } else {
                setStatus("이름, 보호자 연락처, 혈액형은 필수로 입력해주세요.", true);
            }
        });

        // Start the application
        initializeFirebase();

    </script>
</body>
</html>
