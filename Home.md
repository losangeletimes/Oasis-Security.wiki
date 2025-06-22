<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AskQst - Test Your Computer Science Knowledge</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Custom font for a better look */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8; /* Light blue-gray background */
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-4">
    <div class="bg-white rounded-xl shadow-lg p-6 md:p-8 w-full max-w-md border border-gray-200">
        <div class="text-center mb-6">
            <h1 class="text-3xl font-bold text-gray-800 mb-2">AskQst App</h1>
            <p class="text-lg text-gray-600">Test Your Computer Science Knowledge</p>
        </div>

        <div class="flex justify-center items-center mb-6 space-x-4">
            <img src="https://github.com/user-attachments/assets/377e1254-6170-4b48-a135-1e1a3867f041" alt="Google Cloud Logo" class="h-10">
            <img src="https://github.com/user-attachments/assets/e989dfcb-e060-4d02-a984-a2e37a39f283" alt="Gemini Logo" class="h-10">
        </div>

        <form id="questionForm" class="space-y-4">
            <div>
                <label for="question" class="block text-gray-700 text-sm font-medium mb-1">Ask your question:</label>
                <input type="text" name="question" id="question" required
                       class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 transition duration-200 ease-in-out">
            </div>

            <div>
                <label for="answer" class="block text-gray-700 text-sm font-medium mb-1">Your Answer (Yes/No):</label>
                <input type="text" name="answer" id="answer" required placeholder="Type Yes or No"
                       class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 transition duration-200 ease-in-out">
            </div>

            <button type="submit" id="submitButton"
                    class="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition duration-300 ease-in-out shadow-md">
                Submit Answer
            </button>
        </form>

        <div id="responseContainer" class="mt-6 p-4 rounded-lg text-center transition-all duration-300 ease-in-out hidden">
            <h3 id="responseText" class="text-lg font-semibold text-gray-800"></h3>
        </div>

        <div id="loadingIndicator" class="mt-6 text-center hidden">
            <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600 mx-auto"></div>
            <p class="mt-2 text-gray-600">Evaluating your answer...</p>
        </div>

        <div id="errorContainer" class="mt-6 p-4 bg-red-100 border border-red-400 text-red-700 rounded-lg hidden">
            <p id="errorMessage"></p>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const form = document.getElementById('questionForm');
            const questionInput = document.getElementById('question');
            const answerInput = document.getElementById('answer');
            const submitButton = document.getElementById('submitButton');
            const responseContainer = document.getElementById('responseContainer');
            const responseText = document.getElementById('responseText');
            const loadingIndicator = document.getElementById('loadingIndicator');
            const errorContainer = document.getElementById('errorContainer');
            const errorMessage = document.getElementById('errorMessage');

            // Function to display messages
            const displayMessage = (container, message, type) => {
                container.classList.remove('hidden');
                if (type === 'success') {
                    container.classList.remove('bg-red-100', 'border-red-400', 'text-red-700');
                    container.classList.add('bg-blue-50', 'border-blue-300', 'text-blue-800');
                } else if (type === 'error') {
                    container.classList.remove('bg-blue-50', 'border-blue-300', 'text-blue-800');
                    container.classList.add('bg-red-100', 'border-red-400', 'text-red-700');
                }
                responseText.innerHTML = message; // Use innerHTML for potential bolding
            };

            // Function to hide all message containers
            const hideAllMessages = () => {
                responseContainer.classList.add('hidden');
                loadingIndicator.classList.add('hidden');
                errorContainer.classList.add('hidden');
            };

            form.addEventListener('submit', async (event) => {
                event.preventDefault(); // Prevent default form submission

                hideAllMessages(); // Clear previous messages
                loadingIndicator.classList.remove('hidden'); // Show loading indicator
                submitButton.disabled = true; // Disable button during processing

                const question = questionInput.value.trim();
                const answer = answerInput.value.trim();

                // Basic validation for Yes/No answer
                if (!['yes', 'no'].includes(answer.toLowerCase())) {
                    displayMessage(errorContainer, 'Please enter "Yes" or "No" for your answer.', 'error');
                    loadingIndicator.classList.add('hidden');
                    submitButton.disabled = false;
                    return;
                }

                // Construct the prompt for the Gemini API
                const prompt = `You are an expert in Computer Science. A user has provided a computer science question and a 'Yes' or 'No' answer. Your task is to evaluate if their 'Yes' or 'No' answer is correct for the given question. Respond *only* with 'CORRECT' if the answer is correct, or 'INCORRECT' if the answer is incorrect, followed by a brief, concise explanation (1-2 sentences) of why.

                Question: ${question}
                User's Answer: ${answer}`;

                let chatHistory = [];
                chatHistory.push({ role: "user", parts: [{ text: prompt }] });
                const payload = { contents: chatHistory };
                const apiKey = ""; // Canvas will provide this in runtime

                try {
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${apiKey}`;
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        const errorData = await response.json();
                        throw new Error(`API error: ${response.status} - ${errorData.error.message || 'Unknown error'}`);
                    }

                    const result = await response.json();

                    if (result.candidates && result.candidates.length > 0 &&
                        result.candidates[0].content && result.candidates[0].content.parts &&
                        result.candidates[0].content.parts.length > 0) {
                        const geminiResponse = result.candidates[0].content.parts[0].text;

                        // Basic parsing of Gemini's response
                        let displayResponse = geminiResponse;
                        let responseType = 'success'; // Default to success for displaying response

                        if (geminiResponse.toUpperCase().startsWith('CORRECT')) {
                            displayResponse = `<span class="text-green-700 font-bold">CORRECT:</span> ${geminiResponse.substring('CORRECT:'.length).trim()}`;
                        } else if (geminiResponse.toUpperCase().startsWith('INCORRECT')) {
                            displayResponse = `<span class="text-red-700 font-bold">INCORRECT:</span> ${geminiResponse.substring('INCORRECT:'.length).trim()}`;
                        }

                        displayMessage(responseContainer, displayResponse, responseType);
                    } else {
                        throw new Error('Unexpected API response format.');
                    }

                } catch (error) {
                    console.error('Error fetching from Gemini API:', error);
                    displayMessage(errorContainer, `Failed to get an answer: ${error.message}. Please try again.`, 'error');
                } finally {
                    loadingIndicator.classList.add('hidden'); // Hide loading indicator
                    submitButton.disabled = false; // Re-enable button
                }
            });
        });
    </script>
</body>
</html>
