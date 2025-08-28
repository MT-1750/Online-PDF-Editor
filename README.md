<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Online PDF Editor</title>
    <!-- Use Inter font for a clean, modern look -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Load Tailwind CSS from CDN for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Core PDF libraries -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #e0f2fe; /* A light blue background */
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 24 24' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M18 10h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4V8h2V6H4V4h2V2h2v2h2v2h2v-2h2V2h2v2h2V2h2v2h-2v2h2v2h-2v2h-2v-2zM12 2v2H8V2H6v2H4v2h2v2h2v2h2v-2h2v2h2v-2h2v-2h-2V6h2V4h-2V2zM6 16h2v-2h2v2h2v-2h2v2h2v-2h2v2h2v-2h2v-2h-2v-2h-2v2h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4v2H2v2h2v2h2zM4 18h2v-2h2v2h2v-2h2v2h2v-2h2v2h2v-2h2v2h-2v2h2v2h-2v-2h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4v2zM6 14v2h2v-2h2v2h2v-2h2v2h2v-2h2v2h2v-2h2v-2h-2v2h-2v-2h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4v2H2v-2h2zM12 10v2h2v-2h2v2h2v-2h2v2h-2v2h2v2h-2v-2h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4v2H2v-2h2v-2h-2V8h2v2h2v-2h2v2h2zM14 6v2h2v-2h2v2h2v-2h2v2h-2v2h2v2h-2v-2h-2v2h-2v-2h-2v2h-2v-2H8v2H6v-2H4v2H2v-2h2V4h-2V2h2v2h2z' fill='%23bfdbfe' fill-opacity='0.2'%3E%3C/path%3E%3C/svg%3E");
            color: #1f2937;
        }
        /* Custom styling for the file input label to create a better UX */
        .file-input-label {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1rem;
            border: 2px dashed #93c5fd;
            border-radius: 1rem;
            cursor: pointer;
            background-color: #eff6ff;
            color: #60a5fa;
            font-weight: 500;
            transition: all 0.2s ease-in-out;
        }
        .file-input-label:hover {
            border-color: #60a5fa;
            background-color: #dbeafe;
        }
        .file-input-label:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body class="p-4 sm:p-8 min-h-screen flex items-center justify-center flex-col">

    <div class="container mx-auto max-w-5xl p-6 bg-white rounded-2xl shadow-xl border border-gray-200 mb-8">
        <h1 class="text-3xl sm:text-4xl font-bold text-center text-gray-800 mb-2">Online PDF Editor</h1>
        <p class="text-center text-gray-500 mb-8">Effortlessly manage your documents. Convert, merge, resize, and split PDFs.</p>

        <!-- Loading Indicator -->
        <div id="loading" class="hidden flex flex-col items-center justify-center p-6 bg-blue-50 rounded-lg border border-blue-200 mb-8">
            <div class="animate-spin rounded-full h-12 w-12 border-4 border-blue-500 border-t-transparent"></div>
            <p class="mt-4 text-blue-700 font-medium">Processing your files...</p>
        </div>

        <!-- Message Box/Modal -->
        <div id="modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-gray-900 bg-opacity-50 transition-opacity duration-300">
            <div class="bg-white p-6 rounded-xl shadow-2xl max-w-sm w-full mx-4">
                <div class="flex justify-between items-center mb-4">
                    <h3 id="modalTitle" class="text-xl font-bold text-gray-800">Message</h3>
                    <button id="closeModalBtn" class="text-gray-500 hover:text-gray-700">&times;</button>
                </div>
                <p id="modalMessage" class="text-gray-600"></p>
                <div class="flex justify-end mt-4">
                    <button id="okModalBtn" class="bg-blue-600 text-white py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">OK</button>
                </div>
            </div>
        </div>

        <!-- Conversion Sections Grid - Stacks on mobile, goes to 2 columns on medium screens and up -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-8">

            <!-- Image to PDF Converter -->
            <div class="bg-gray-50 p-6 rounded-xl border border-gray-200 transition-all hover:shadow-lg">
                <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">🖼️</span> Images to PDF
                </h2>
                <p class="text-gray-500 text-sm mb-4">Select one or more images to combine into a single PDF file.</p>
                <label for="imageToPdfInput" class="file-input-label">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
                    </svg>
                    Choose Images
                </label>
                <input type="file" id="imageToPdfInput" multiple accept="image/*" class="hidden">
                <!-- Responsive layout for size selection -->
                <div class="flex flex-col sm:flex-row items-center space-y-4 sm:space-y-0 sm:space-x-4 mt-4">
                    <label for="imagePdfSize" class="text-gray-600 font-medium whitespace-nowrap">Page Size:</label>
                    <select id="imagePdfSize" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent">
                        <option value="a4">A4 (210 x 297 mm)</option>
                        <option value="letter">Letter (8.5 x 11 in)</option>
                        <option value="legal">Legal (8.5 x 14 in)</option>
                        <option value="a3">A3 (297 x 420 mm)</option>
                        <option value="a5">A5 (148 x 210 mm)</option>
                        <option value="b4">B4 (257 x 364 mm)</option>
                        <option value="b5">B5 (182 x 257 mm)</option>
                        <option value="custom">Custom Size</option>
                    </select>
                </div>
                <!-- Custom Size Inputs for Image to PDF -->
                <div id="imageCustomSize" class="hidden flex flex-col sm:flex-row items-center space-y-4 sm:space-y-0 sm:space-x-4 mt-4">
                    <input type="number" id="imageCustomWidth" placeholder="Width" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm" />
                    <span class="text-gray-500">x</span>
                    <input type="number" id="imageCustomHeight" placeholder="Height" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm" />
                    <select id="imageCustomUnit" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm">
                        <option value="pt">Points (pt)</option>
                        <option value="in">Inches (in)</option>
                        <option value="cm">Centimeters (cm)</option>
                        <option value="px">Pixels (px)</option>
                    </select>
                </div>
                <button id="convertImagesToPdfBtn" class="w-full bg-blue-600 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-blue-700 transition-colors disabled:bg-gray-400 mt-4">Create PDF</button>
                <a id="imagesToPdfDownloadLink" class="hidden text-center mt-4 w-full bg-green-500 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-green-600 transition-colors" href="#" download>Download PDF</a>
            </div>

            <!-- Merge PDFs -->
            <div class="bg-gray-50 p-6 rounded-xl border border-gray-200 transition-all hover:shadow-lg">
                <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">➕</span> Merge PDFs
                </h2>
                <p class="text-gray-500 text-sm mb-4">Select multiple PDF files to combine into a single document.</p>
                <label for="mergePdfInput" class="file-input-label">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
                    </svg>
                    Choose PDFs
                </label>
                <input type="file" id="mergePdfInput" multiple accept=".pdf" class="hidden">
                <div id="mergeFileList" class="mt-4 text-gray-600 text-sm"></div>
                <button id="mergePdfsBtn" class="w-full bg-blue-600 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-blue-700 transition-colors disabled:bg-gray-400 mt-4">Merge PDFs</button>
                <a id="mergePdfDownloadLink" class="hidden text-center mt-4 w-full bg-green-500 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-green-600 transition-colors" href="#" download>Download Merged PDF</a>
            </div>

            <!-- Resize PDF -->
            <div class="bg-gray-50 p-6 rounded-xl border border-gray-200 transition-all hover:shadow-lg">
                <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">📐</span> Resize PDF
                </h2>
                <p class="text-gray-500 text-sm mb-4">Change the page size of an existing PDF document.</p>
                <label for="resizePdfInput" class="file-input-label">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" />
                    </svg>
                    Choose PDF
                </label>
                <input type="file" id="resizePdfInput" accept=".pdf" class="hidden">
                <div class="flex flex-col sm:flex-row items-center space-y-4 sm:space-y-0 sm:space-x-4 mt-4">
                    <label for="resizePdfSize" class="text-gray-600 font-medium whitespace-nowrap">New Size:</label>
                    <select id="resizePdfSize" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent">
                        <option value="a4">A4 (210 x 297 mm)</option>
                        <option value="letter">Letter (8.5 x 11 in)</option>
                        <option value="legal">Legal (8.5 x 14 in)</option>
                        <option value="a3">A3 (297 x 420 mm)</option>
                        <option value="a5">A5 (148 x 210 mm)</option>
                        <option value="b4">B4 (257 x 364 mm)</option>
                        <option value="b5">B5 (182 x 257 mm)</option>
                        <option value="custom">Custom Size</option>
                    </select>
                </div>
                <!-- Custom Size Inputs for Resize PDF -->
                <div id="resizeCustomSize" class="hidden flex flex-col sm:flex-row items-center space-y-4 sm:space-y-0 sm:space-x-4 mt-4">
                    <input type="number" id="resizeCustomWidth" placeholder="Width" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm" />
                    <span class="text-gray-500">x</span>
                    <input type="number" id="resizeCustomHeight" placeholder="Height" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm" />
                    <select id="resizeCustomUnit" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm">
                        <option value="pt">Points (pt)</option>
                        <option value="in">Inches (in)</option>
                        <option value="cm">Centimeters (cm)</option>
                        <option value="px">Pixels (px)</option>
                    </select>
                </div>
                <button id="resizePdfBtn" class="w-full bg-blue-600 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-blue-700 transition-colors disabled:bg-gray-400 mt-4">Resize PDF</button>
                <a id="resizePdfDownloadLink" class="hidden text-center mt-4 w-full bg-green-500 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-green-600 transition-colors" href="#" download>Download Resized PDF</a>
            </div>

            <!-- Split PDF -->
            <div class="bg-gray-50 p-6 rounded-xl border border-gray-200 transition-all hover:shadow-lg">
                <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                    <span class="mr-2">✂️</span> Split PDF
                </h2>
                <p class="text-gray-500 text-sm mb-4">Split a multi-page PDF into individual single-page files.</p>
                <label for="splitPdfInput" class="file-input-label">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
                    </svg>
                    Choose PDF
                </label>
                <input type="file" id="splitPdfInput" accept=".pdf" class="hidden">
                <button id="splitPdfBtn" class="w-full bg-blue-600 text-white py-3 px-6 rounded-lg font-bold shadow-md hover:bg-blue-700 transition-colors disabled:bg-gray-400 mt-4">Split PDF</button>
                <div id="splitPdfDownloadContainer" class="hidden flex-col items-center mt-4 w-full">
                    <p class="text-green-700 font-semibold mb-2">Download Options:</p>
                    <button id="downloadSplitZipBtn" class="bg-blue-600 text-white py-2 px-4 rounded-lg font-bold shadow-md hover:bg-blue-700 transition-colors">Download All as ZIP</button>
                    <div id="splitPdfDownloadLinks" class="flex flex-col space-y-2 mt-4 w-full"></div>
                </div>
            </div>

        </div>

        <!-- Unit Conversion Calculator -->
        <div class="bg-gray-100 p-6 rounded-xl border border-gray-200 mt-8">
            <h2 class="text-2xl font-semibold text-gray-700 mb-4 flex items-center">
                <span class="mr-2">🧮</span> Unit Converter
            </h2>
            <p class="text-gray-500 text-sm mb-4">Convert between different page size units.</p>
            <!-- Responsive grid for the converter inputs -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-end">
                <div>
                    <label for="inputValue" class="block text-sm font-medium text-gray-700 mb-1">Value to Convert</label>
                    <input type="number" id="inputValue" placeholder="Enter value" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
                </div>
                <div>
                    <label for="inputUnit" class="block text-sm font-medium text-gray-700 mb-1">From Unit</label>
                    <select id="inputUnit" class="w-full px-3 py-2 border border-gray-300 rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                        <option value="pt">Points (pt)</option>
                        <option value="in">Inches (in)</option>
                        <option value="cm">Centimeters (cm)</option>
                        <option value="px">Pixels (px)</option>
                    </select>
                </div>
            </div>
            <div class="text-center my-4">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mx-auto text-gray-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13l-3 3m0 0l-3-3m3 3V8m0 0l-3 3m3-3l3 3m3 0V8m0 0l-3 3m3-3l3 3M9 13v-2m0 0h6m-6 0h6m-6 0h6m-6 0h6m-6 0h6" />
                </svg>
            </div>
            <div class="bg-white p-4 rounded-lg border border-gray-300">
                <h3 class="text-md font-semibold text-gray-700 mb-2">Results:</h3>
                <!-- Responsive grid for the results display -->
                <div id="conversionResults" class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-gray-600 text-sm">
                    <p><strong>Inches:</strong> <span id="resultIn">0</span> in</p>
                    <p><strong>Centimeters:</strong> <span id="resultCm">0</span> cm</p>
                    <p><strong>Points:</strong> <span id="resultPt">0</span> pt</p>
                    <p><strong>Pixels:</strong> <span id="resultPx">0</span> px</p>
                </div>
            </div>
        </div>

    </div>
    
    <!-- Footer -->
    <footer class="mt-8 py-4 w-full text-center text-gray-600 text-sm">
        <p>Built with ❤️</p>
        <p>&copy; 2025 Online PDF Editor. All rights reserved.</p>
    </footer>

    <script>
        // Global variables for libraries
        const { PDFDocument, StandardFonts, rgb } = PDFLib;
        const { jsPDF } = window.jspdf;

        // Utility function to show a modal with a message
        const showModal = (title, message) => {
            document.getElementById('modalTitle').textContent = title;
            document.getElementById('modalMessage').textContent = message;
            document.getElementById('modal').classList.remove('hidden');
            document.getElementById('modal').classList.add('flex');
        };

        // Utility function to hide the modal
        const hideModal = () => {
            document.getElementById('modal').classList.add('hidden');
            document.getElementById('modal').classList.remove('flex');
        };
        
        document.getElementById('closeModalBtn').addEventListener('click', hideModal);
        document.getElementById('okModalBtn').addEventListener('click', hideModal);

        // Helper function to show and hide the loading indicator
        const showLoading = () => {
            document.getElementById('loading').classList.remove('hidden');
            document.getElementById('loading').classList.add('flex');
        };
        const hideLoading = () => {
            document.getElementById('loading').classList.add('hidden');
            document.getElementById('loading').classList.remove('flex');
        };

        // Stores converted files for zipping
        let splitPdfFiles = [];

        // Helper function to convert units to points
        const convertToPoints = (value, unit) => {
            switch (unit) {
                case 'in': return value * 72;
                case 'cm': return value * 28.3465;
                case 'px': return value * 0.75;
                case 'pt':
                default: return value;
            }
        };

        // Helper function to get page dimensions from a selected size or custom inputs
        const getPageDimensions = (size, widthInputId, heightInputId, unitInputId) => {
            const sizeMap = {
                'a4': { width: 595.28, height: 841.89 },
                'letter': { width: 612, height: 792 },
                'legal': { width: 612, height: 1008 },
                'a3': { width: 841.89, height: 1190.55 },
                'a5': { width: 419.53, height: 595.28 },
                'b4': { width: 728.5, height: 1031.8 },
                'b5': { width: 515.9, height: 728.5 }
            };

            if (size === 'custom') {
                const customWidth = parseFloat(document.getElementById(widthInputId).value);
                const customHeight = parseFloat(document.getElementById(heightInputId).value);
                const customUnit = document.getElementById(unitInputId).value;

                if (isNaN(customWidth) || isNaN(customHeight) || customWidth <= 0 || customHeight <= 0) {
                    showModal("Invalid Dimensions", "Please enter valid, positive numbers for custom width and height.");
                    return null;
                }

                return {
                    width: convertToPoints(customWidth, customUnit),
                    height: convertToPoints(customHeight, customUnit)
                };
            }

            return sizeMap[size];
        };

        // Function to handle showing/hiding custom size inputs
        const toggleCustomSizeInputs = (selectId, customInputsId) => {
            const selectElement = document.getElementById(selectId);
            const customInputsElement = document.getElementById(customInputsId);
            selectElement.addEventListener('change', (e) => {
                if (e.target.value === 'custom') {
                    customInputsElement.classList.remove('hidden');
                    customInputsElement.classList.add('flex');
                } else {
                    customInputsElement.classList.add('hidden');
                    customInputsElement.classList.remove('flex');
                }
            });
        };

        // Initialize listeners for custom size inputs
        toggleCustomSizeInputs('imagePdfSize', 'imageCustomSize');
        toggleCustomSizeInputs('resizePdfSize', 'resizeCustomSize');

        // Event Listeners for file inputs to update labels
        document.getElementById('imageToPdfInput').addEventListener('change', (e) => {
            const fileCount = e.target.files.length;
            const label = document.querySelector('label[for="imageToPdfInput"]');
            label.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" /></svg> ${fileCount} Image${fileCount > 1 ? 's' : ''} Selected`;
        });
        document.getElementById('mergePdfInput').addEventListener('change', (e) => {
            const fileCount = e.target.files.length;
            const label = document.querySelector('label[for="mergePdfInput"]');
            const fileList = document.getElementById('mergeFileList');
            fileList.innerHTML = '';
            for (let i = 0; i < e.target.files.length; i++) {
                const fileName = e.target.files[i].name;
                fileList.innerHTML += `<p class="mt-1">- ${fileName}</p>`;
            }
            label.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" /></svg> ${fileCount} PDF${fileCount > 1 ? 's' : ''} Selected`;
        });
        document.getElementById('resizePdfInput').addEventListener('change', (e) => {
            const fileName = e.target.files[0]?.name || "Choose PDF";
            const label = document.querySelector('label[for="resizePdfInput"]');
            label.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" /></svg> ${fileName}`;
        });
        document.getElementById('splitPdfInput').addEventListener('change', (e) => {
            const fileName = e.target.files[0]?.name || "Choose PDF";
            const label = document.querySelector('label[for="splitPdfInput"]');
            label.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" /></svg> ${fileName}`;
        });
        
        // --- Conversion Logic ---

        // Convert Images to PDF
        document.getElementById('convertImagesToPdfBtn').addEventListener('click', async () => {
            const fileInput = document.getElementById('imageToPdfInput');
            if (!fileInput.files.length) {
                showModal("Error", "Please select one or more image files first.");
                return;
            }

            showLoading();
            try {
                const files = fileInput.files;
                const pageSize = document.getElementById('imagePdfSize').value;
                const dimensions = getPageDimensions(pageSize, 'imageCustomWidth', 'imageCustomHeight', 'imageCustomUnit');
                
                if (!dimensions) {
                    hideLoading();
                    return;
                }
                const { width, height } = dimensions;

                const { jsPDF } = window.jspdf;
                const doc = new jsPDF({
                    orientation: width > height ? 'landscape' : 'portrait',
                    unit: 'pt',
                    format: [width, height]
                });

                for (let i = 0; i < files.length; i++) {
                    const file = files[i];
                    const imgData = await new Promise(resolve => {
                        const reader = new FileReader();
                        reader.onload = (e) => resolve(e.target.result);
                        reader.readAsDataURL(file);
                    });

                    const img = new Image();
                    await new Promise(resolve => {
                        img.onload = resolve;
                        img.src = imgData;
                    });
                    
                    const imgWidth = img.width;
                    const imgHeight = img.height;
                    let ratio = Math.min(width / imgWidth, height / imgHeight);
                    const scaledWidth = imgWidth * ratio;
                    const scaledHeight = imgHeight * ratio;

                    const x = (width - scaledWidth) / 2;
                    const y = (height - scaledHeight) / 2;

                    if (i > 0) doc.addPage();
                    doc.addImage(imgData, file.type.split('/')[1].toUpperCase(), x, y, scaledWidth, scaledHeight);
                }

                const pdfBlob = doc.output('blob');
                const url = URL.createObjectURL(pdfBlob);
                const downloadLink = document.getElementById('imagesToPdfDownloadLink');
                downloadLink.href = url;
                downloadLink.download = 'converted_images.pdf';
                downloadLink.classList.remove('hidden');
                
            } catch (error) {
                showModal("Conversion Error", "Failed to create PDF. Please try again.");
                console.error("Image to PDF conversion error:", error);
            } finally {
                hideLoading();
            }
        });

        // Merge PDFs
        document.getElementById('mergePdfsBtn').addEventListener('click', async () => {
            const fileInput = document.getElementById('mergePdfInput');
            if (fileInput.files.length < 2) {
                showModal("Error", "Please select at least two PDF files to merge.");
                return;
            }
            
            showLoading();
            try {
                const mergedPdf = await PDFDocument.create();
                
                for (const file of fileInput.files) {
                    const pdfBytes = await file.arrayBuffer();
                    const pdfDoc = await PDFDocument.load(pdfBytes);
                    const copiedPages = await mergedPdf.copyPages(pdfDoc, pdfDoc.getPageIndices());
                    copiedPages.forEach((page) => mergedPdf.addPage(page));
                }

                const mergedPdfBytes = await mergedPdf.save();
                const blob = new Blob([mergedPdfBytes], { type: 'application/pdf' });
                const url = URL.createObjectURL(blob);

                const downloadLink = document.getElementById('mergePdfDownloadLink');
                downloadLink.href = url;
                downloadLink.download = 'merged_document.pdf';
                downloadLink.classList.remove('hidden');
            } catch (error) {
                showModal("Merging Error", "Failed to merge PDFs. Please ensure all files are valid PDF documents.");
                console.error("Merging error:", error);
            } finally {
                hideLoading();
            }
        });

        // Resize PDF
        document.getElementById('resizePdfBtn').addEventListener('click', async () => {
            const fileInput = document.getElementById('resizePdfInput');
            if (!fileInput.files.length) {
                showModal("Error", "Please select a PDF file to resize.");
                return;
            }
            
            showLoading();
            try {
                const file = fileInput.files[0];
                const pdfBytes = await file.arrayBuffer();
                const pdfDoc = await PDFDocument.load(pdfBytes);
                
                const newDoc = await PDFDocument.create();
                const newSize = document.getElementById('resizePdfSize').value;
                const dimensions = getPageDimensions(newSize, 'resizeCustomWidth', 'resizeCustomHeight', 'resizeCustomUnit');
                
                if (!dimensions) {
                    hideLoading();
                    return;
                }
                const { width, height } = dimensions;
                
                const pageIndices = pdfDoc.getPageIndices();
                for (const index of pageIndices) {
                    const [copiedPage] = await newDoc.copyPages(pdfDoc, [index]);
                    const page = newDoc.addPage([width, height]);
                    
                    const { width: oldWidth, height: oldHeight } = copiedPage.getSize();
                    const ratio = Math.min(width / oldWidth, height / oldHeight);
                    const scaledWidth = oldWidth * ratio;
                    const scaledHeight = oldHeight * ratio;
                    
                    const x = (width - scaledWidth) / 2;
                    const y = (height - scaledHeight) / 2;
                    
                    page.drawPage(copiedPage, {
                        x,
                        y,
                        width: scaledWidth,
                        height: scaledHeight
                    });
                }

                const resizedPdfBytes = await newDoc.save();
                const blob = new Blob([resizedPdfBytes], { type: 'application/pdf' });
                const url = URL.createObjectURL(blob);
                
                const downloadLink = document.getElementById('resizePdfDownloadLink');
                downloadLink.href = url;
                downloadLink.download = 'resized_document.pdf';
                downloadLink.classList.remove('hidden');

            } catch (error) {
                showModal("Resizing Error", "Failed to resize PDF. Please ensure the file is a valid PDF document.");
                console.error("Resizing error:", error);
            } finally {
                hideLoading();
            }
        });

        // Split PDF
        document.getElementById('splitPdfBtn').addEventListener('click', async () => {
            const fileInput = document.getElementById('splitPdfInput');
            if (!fileInput.files.length) {
                showModal("Error", "Please select a PDF file to split.");
                return;
            }
            
            showLoading();
            try {
                const file = fileInput.files[0];
                const pdfBytes = await file.arrayBuffer();
                const pdfDoc = await PDFDocument.load(pdfBytes);
                const numPages = pdfDoc.getPageCount();
                splitPdfFiles = []; // Clear previous results

                const downloadLinksContainer = document.getElementById('splitPdfDownloadLinks');
                downloadLinksContainer.innerHTML = '';
                
                for (let i = 0; i < numPages; i++) {
                    const newPdf = await PDFDocument.create();
                    const [copiedPage] = await newPdf.copyPages(pdfDoc, [i]);
                    newPdf.addPage(copiedPage);

                    const pageBytes = await newPdf.save();
                    const blob = new Blob([pageBytes], { type: 'application/pdf' });

                    const fileName = `${file.name.replace('.pdf', '')}_page_${i + 1}.pdf`;
                    splitPdfFiles.push({ blob, fileName });

                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = fileName;
                    a.textContent = `Download Page ${i + 1}`;
                    a.className = "text-center w-full bg-blue-500 text-white py-2 px-4 rounded-lg font-bold shadow-md hover:bg-blue-600 transition-colors";
                    downloadLinksContainer.appendChild(a);
                }

                document.getElementById('splitPdfDownloadContainer').classList.remove('hidden');
            } catch (error) {
                showModal("Splitting Error", "Failed to split PDF. Please ensure the file is a valid PDF document.");
                console.error("Splitting error:", error);
            } finally {
                hideLoading();
            }
        });

        // Download split files as a ZIP
        document.getElementById('downloadSplitZipBtn').addEventListener('click', async () => {
            if (splitPdfFiles.length === 0) {
                showModal("Error", "No pages to download. Please split a PDF first.");
                return;
            }
            
            showLoading();
            const zip = new JSZip();
            
            splitPdfFiles.forEach(file => {
                zip.file(file.fileName, file.blob);
            });
            
            try {
                const zipBlob = await zip.generateAsync({ type: "blob" });
                const url = URL.createObjectURL(zipBlob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'split_pages.zip';
                a.click();
                URL.revokeObjectURL(url);
            } catch (error) {
                showModal("Zipping Error", "Failed to create zip file. Please try again.");
                console.error("Zipping error:", error);
            } finally {
                hideLoading();
            }
        });

        // --- Unit Conversion Logic ---
        const convertUnits = () => {
            const value = parseFloat(document.getElementById('inputValue').value);
            const unit = document.getElementById('inputUnit').value;

            if (isNaN(value)) {
                document.getElementById('resultIn').textContent = '0';
                document.getElementById('resultCm').textContent = '0';
                document.getElementById('resultPt').textContent = '0';
                document.getElementById('resultPx').textContent = '0';
                return;
            }

            const points = convertToPoints(value, unit);

            document.getElementById('resultIn').textContent = (points / 72).toFixed(2);
            document.getElementById('resultCm').textContent = (points / 28.3465).toFixed(2);
            document.getElementById('resultPt').textContent = points.toFixed(2);
            document.getElementById('resultPx').textContent = (points / 0.75).toFixed(2);
        };

        document.getElementById('inputValue').addEventListener('input', convertUnits);
        document.getElementById('inputUnit').addEventListener('change', convertUnits);
        
        // Initial conversion on page load
        convertUnits();
    </script>
</body>
</html>
