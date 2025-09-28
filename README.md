# Jogo-da-memoria
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jogo da Memória</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Poppins', sans-serif;
        }
        .game-board {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1rem;
            perspective: 1000px;
        }
        .card {
            transform-style: preserve-3d;
            transition: transform 0.6s;
            cursor: pointer;
        }
        .card.is-flipped {
            transform: rotateY(180deg);
        }
        .card-face {
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        .card-face--front {
            transform: rotateY(180deg);
        }
    </style>
</head>
<body class="bg-slate-100 flex flex-col items-center justify-center min-h-screen p-4 text-slate-800">

    <div class="w-full max-w-2xl mx-auto">
        <h1 class="text-4xl md:text-5xl font-bold text-center text-slate-700 mb-4">Jogo da Memória</h1>
        
        <!-- Painel de Status -->
        <div class="flex justify-between items-center bg-white rounded-lg shadow-md p-4 mb-6">
            <div class="text-center">
                <span class="text-lg font-semibold">Movimentos</span>
                <p id="moves" class="text-2xl font-bold text-sky-600">0</p>
            </div>
            <div class="text-center">
                <span class="text-lg font-semibold">Tempo</span>
                <p id="timer" class="text-2xl font-bold text-sky-600">0s</p>
            </div>
            <button id="restart-btn" class="bg-sky-600 text-white font-semibold py-2 px-6 rounded-lg shadow-md hover:bg-sky-700 transition-colors duration-300">
                Reiniciar
            </button>
        </div>

        <!-- Tabuleiro do Jogo -->
        <div id="game-board" class="game-board w-full aspect-square">
            <!-- As cartas serão geradas pelo JavaScript -->
        </div>
    </div>

    <!-- Modal de Vitória -->
    <div id="win-modal" class="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center hidden">
        <div class="bg-white rounded-xl shadow-2xl p-8 text-center transform scale-95 transition-transform duration-300">
            <h2 class="text-4xl font-bold text-yellow-500 mb-4">Parabéns!</h2>
            <p class="text-xl text-slate-600 mb-6">Você encontrou todos os pares!</p>
            <div class="flex justify-around text-lg mb-8">
                <p><strong>Tempo Final:</strong> <span id="final-time"></span></p>
                <p><strong>Total de Movimentos:</strong> <span id="final-moves"></span></p>
            </div>
            <button id="play-again-btn" class="w-full bg-sky-600 text-white font-bold py-3 px-6 rounded-lg shadow-lg hover:bg-sky-700 transition-colors duration-300 text-xl">
                Jogar Novamente
            </button>
        </div>
    </div>

    <script>
        const gameBoard = document.getElementById('game-board');
        const movesElement = document.getElementById('moves');
        const timerElement = document.getElementById('timer');
        const restartBtn = document.getElementById('restart-btn');
        const playAgainBtn = document.getElementById('play-again-btn');
        const winModal = document.getElementById('win-modal');

        // Emojis para as cartas
        const emojis = ['🐶', '🐱', '🐭', '🐹', '🐰', '🦊', '🐻', '🐼'];
        const cardValues = [...emojis, ...emojis];

        let hasFlippedCard = false;
        let lockBoard = false;
        let firstCard, secondCard;
        let moves = 0;
        let matches = 0;
        let timer;
        let seconds = 0;

        // Função para embaralhar as cartas
        function shuffle(array) {
            let currentIndex = array.length, randomIndex;
            while (currentIndex !== 0) {
                randomIndex = Math.floor(Math.random() * currentIndex);
                currentIndex--;
                [array[currentIndex], array[randomIndex]] = [
                    array[randomIndex], array[currentIndex]];
            }
            return array;
        }

        // Função para criar o tabuleiro
        function createBoard() {
            gameBoard.innerHTML = '';
            const shuffledCards = shuffle(cardValues);
            shuffledCards.forEach(value => {
                const card = document.createElement('div');
                card.classList.add('card', 'w-full', 'h-full', 'relative', 'rounded-lg');
                card.dataset.value = value;

                card.innerHTML = `
                    <div class="card-face card-face--back w-full h-full flex items-center justify-center bg-sky-500 rounded-lg shadow-md text-4xl text-white">?</div>
                    <div class="card-face card-face--front w-full h-full flex items-center justify-center bg-white rounded-lg shadow-lg text-5xl">${value}</div>
                `;
                
                card.addEventListener('click', flipCard);
                gameBoard.appendChild(card);
            });
        }
        
        // Função para iniciar o temporizador
        function startTimer() {
            seconds = 0;
            timerElement.textContent = `${seconds}s`;
            clearInterval(timer); // Limpa qualquer temporizador anterior
            timer = setInterval(() => {
                seconds++;
                timerElement.textContent = `${seconds}s`;
            }, 1000);
        }

        // Função para virar uma carta
        function flipCard() {
            if (lockBoard || this === firstCard) return;

            this.classList.add('is-flipped');
            
            if (!hasFlippedCard) {
                // Primeiro clique
                hasFlippedCard = true;
                firstCard = this;
                if(moves === 0 && seconds === 0) {
                    startTimer();
                }
            } else {
                // Segundo clique
                hasFlippedCard = false;
                secondCard = this;
                incrementMoves();
                checkForMatch();
            }
        }
        
        // Função para incrementar os movimentos
        function incrementMoves() {
            moves++;
            movesElement.textContent = moves;
        }

        // Função para checar se as cartas formam um par
        function checkForMatch() {
            let isMatch = firstCard.dataset.value === secondCard.dataset.value;
            isMatch ? disableCards() : unflipCards();
        }

        // Função para desabilitar as cartas que formam um par
        function disableCards() {
            firstCard.removeEventListener('click', flipCard);
            secondCard.removeEventListener('click', flipCard);
            
            matches++;
            resetBoard();

            if (matches === emojis.length) {
                endGame();
            }
        }
        
        // Função para desvirar as cartas que não formam um par
        function unflipCards() {
            lockBoard = true;
            setTimeout(() => {
                firstCard.classList.remove('is-flipped');
                secondCard.classList.remove('is-flipped');
                resetBoard();
            }, 1200);
        }

        // Função para resetar as variáveis do tabuleiro
        function resetBoard() {
            [hasFlippedCard, lockBoard] = [false, false];
            [firstCard, secondCard] = [null, null];
        }
        
        // Função para terminar o jogo e mostrar o modal
        function endGame() {
            clearInterval(timer);
            document.getElementById('final-time').textContent = `${seconds}s`;
            document.getElementById('final-moves').textContent = moves;
            winModal.classList.remove('hidden');
            setTimeout(() => {
                 winModal.querySelector('div').classList.add('scale-100');
            }, 10);
        }

        // Função para reiniciar o jogo
        function restartGame() {
            winModal.classList.add('hidden');
            winModal.querySelector('div').classList.remove('scale-100');
            moves = 0;
            matches = 0;
            seconds = 0;
            movesElement.textContent = '0';
            timerElement.textContent = '0s';
            clearInterval(timer);
            resetBoard();
            createBoard();
        }

        // Adiciona os eventos aos botões
        restartBtn.addEventListener('click', restartGame);
        playAgainBtn.addEventListener('click', restartGame);

        // Inicia o jogo pela primeira vez
        createBoard();
    </script>
</body>
</html>
