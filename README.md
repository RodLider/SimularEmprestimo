
<!DOCTYPE html>
<html lang="pt-PT">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CrediFácil - Simulador de Empréstimo</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        
        /* Animações personalizadas */
        .fade-in {
            animation: fadeIn 0.3s ease-out forwards;
        }
        
        .zoom-in {
            animation: zoomIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes zoomIn {
            from { transform: scale(0.95); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        .spin {
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="min-h-screen bg-slate-50 flex flex-col text-slate-800">

    <!-- Vista do Formulário Principal -->
    <div id="formView" class="flex-1 flex flex-col fade-in">
        <!-- Cabeçalho -->
        <header class="bg-blue-600 text-white p-6 shadow-md">
            <div class="max-w-4xl mx-auto flex items-center gap-2">
                <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 12V7H5a2 2 0 0 1 0-4h14v4"/><path d="M3 5v14a2 2 0 0 0 2 2h16v-5H5v-2h16V9H5a2 2 0 0 0-2 2Z"/>
                </svg>
                <h1 class="text-2xl font-bold tracking-tight">CrediFácil</h1>
            </div>
        </header>

        <!-- Conteúdo Principal -->
        <main class="flex-1 max-w-4xl w-full mx-auto p-4 md:p-6 lg:py-10 grid md:grid-cols-2 gap-8 items-start">
            
            <!-- Lado Esquerdo: Marketing / Informação -->
            <div class="space-y-6 pt-4 md:pt-10">
                <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 leading-tight">
                    Veja o seu empréstimo e realize os seus planos hoje.
                </h2>
                <p class="text-lg text-gray-600">
                    Crédito rápido, seguro e sem burocracia. Escolha o valor que precisa e fale com um dos nossos especialistas pelo WhatsApp.
                </p>
                
                <div class="grid grid-cols-2 gap-4 pt-4">
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center text-center gap-2 transition-transform hover:scale-105">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-500"><rect width="16" height="20" x="4" y="2" rx="2" ry="2"/><path d="M9 22v-4h6v4"/><path d="M8 6h.01"/><path d="M16 6h.01"/><path d="M12 6h.01"/><path d="M12 10h.01"/><path d="M12 14h.01"/><path d="M16 10h.01"/><path d="M16 14h.01"/><path d="M8 10h.01"/><path d="M8 14h.01"/></svg>
                        <span class="text-sm font-medium text-gray-700">Construir</span>
                    </div>
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center text-center gap-2 transition-transform hover:scale-105">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-500"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
                        <span class="text-sm font-medium text-gray-700">Reformar</span>
                    </div>
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center text-center gap-2 transition-transform hover:scale-105">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-500"><path d="M4 2v20l2-1 2 1 2-1 2 1 2-1 2 1 2-1 2 1V2l-2 1-2-1-2 1-2-1-2 1-2-1-2 1Z"/><path d="M16 8h-6a2 2 0 1 0 0 4h4a2 2 0 1 1 0 4H8"/><path d="M12 17.5v-11"/></svg>
                        <span class="text-sm font-medium text-gray-700">Pagar dívidas</span>
                    </div>
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center text-center gap-2 transition-transform hover:scale-105">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-500"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9C18.7 10.6 16 10 16 10s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.4 2.9A3.7 3.7 0 0 0 2 12v4c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><path d="M9 17h6"/><circle cx="17" cy="17" r="2"/></svg>
                        <span class="text-sm font-medium text-gray-700">Comprar veículo</span>
                    </div>
                </div>
            </div>

            <!-- Lado Direito: Formulário -->
            <div class="bg-white rounded-2xl shadow-xl p-6 md:p-8 border border-gray-100 relative overflow-hidden">
                <div class="absolute top-0 right-0 w-32 h-32 bg-blue-50 rounded-bl-full -z-10"></div>
                
                <div class="flex items-center gap-3 mb-6">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-600"><rect width="16" height="20" x="4" y="2" rx="2"/><line x1="8" x2="16" y1="6" y2="6"/><line x1="16" x2="16" y1="14" y2="18"/><path d="M16 10h.01"/><path d="M12 10h.01"/><path d="M8 10h.01"/><path d="M12 14h.01"/><path d="M8 14h.01"/><path d="M12 18h.01"/><path d="M8 18h.01"/></svg>
                    <h3 class="text-xl font-bold text-gray-800">Simulador de Crédito</h3>
                </div>

                <form id="loanForm" class="space-y-5">
                    <!-- Nome -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">Nome completo</label>
                        <div class="relative">
                            <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-gray-400"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                            </div>
                            <input type="text" id="name" name="name" required placeholder="Digite o seu nome" class="pl-10 w-full rounded-xl border border-gray-300 py-3 px-4 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all" />
                        </div>
                    </div>

                    <!-- CPF -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">CPF</label>
                        <div class="relative">
                            <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-gray-400"><rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/></svg>
                            </div>
                            <input type="text" id="cpf" name="cpf" required placeholder="000.000.000-00" class="pl-10 w-full rounded-xl border border-gray-300 py-3 px-4 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all" />
                        </div>
                    </div>

                    <!-- Valor -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">De quanto precisa?</label>
                        <select id="amount" name="amount" required class="w-full rounded-xl border border-gray-300 py-3 px-4 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all appearance-none cursor-pointer">
                            <option value="" disabled selected>Selecione um valor</option>
                            <option value="5000">R$ 5.000,00</option>
                            <option value="10000">R$ 10.000,00</option>
                            <option value="20000">R$ 20.000,00</option>
                            <option value="30000">R$ 30.000,00</option>
                            <option value="40000">R$ 40.000,00</option>
                        </select>
                    </div>

                    <!-- Motivo -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">Qual o objetivo do empréstimo?</label>
                        <select id="purpose" name="purpose" required class="w-full rounded-xl border border-gray-300 py-3 px-4 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all appearance-none cursor-pointer">
                            <option value="" disabled selected>Selecione o motivo</option>
                            <option value="construir">Construir</option>
                            <option value="reformar">Reformar</option>
                            <option value="divida">Pagar uma dívida</option>
                            <option value="veiculo">Comprar um veículo</option>
                        </select>
                    </div>

                    <!-- Botão de Submissão -->
                    <button type="submit" id="submitBtn" class="w-full flex items-center justify-center gap-2 py-4 px-4 bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-bold text-lg transition-all transform active:scale-[0.98] mt-4 shadow-lg shadow-blue-200 disabled:opacity-70 disabled:cursor-not-allowed">
                        <span id="submitText" class="flex items-center gap-2">
                            Simular e Chamar no WhatsApp
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7.9 20A9 9 0 1 0 4 16.1L2 22Z"/></svg>
                        </span>
                        <span id="submitSpinner" class="hidden flex items-center gap-2">
                            <svg class="spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                            A preparar WhatsApp...
                        </span>
                    </button>
                    <p class="text-xs text-center text-gray-500 mt-2">
                        Será direcionado para o WhatsApp com um especialista.
                    </p>
                </form>
            </div>
        </main>
    </div>

    <!-- Vista de Sucesso (Oculta por defeito) -->
    <div id="successView" class="hidden min-h-screen bg-slate-50 flex-col items-center justify-center p-4 zoom-in">
        <div class="max-w-md w-full bg-white rounded-2xl shadow-xl p-8 text-center">
            <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
                <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-green-600"><circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/></svg>
            </div>
            <h2 class="text-2xl font-bold text-gray-800 mb-2">Simulação Concluída!</h2>
            <p class="text-gray-600 mb-6">
                A sua solicitação foi preparada. Estamos a redirecioná-lo para o nosso WhatsApp para darmos continuidade.
            </p>
            
            <a id="whatsappLink" href="#" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center gap-2 py-4 px-4 bg-green-500 hover:bg-green-600 text-white rounded-xl font-bold text-lg transition-colors mb-4 shadow-lg shadow-green-200">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7.9 20A9 9 0 1 0 4 16.1L2 22Z"/></svg>
                Abrir WhatsApp Agora
            </a>

            <button id="resetBtn" class="text-gray-500 hover:text-gray-700 text-sm font-medium underline">
                Voltar e fazer nova simulação
            </button>
        </div>
    </div>

    <!-- Script da Lógica -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Referências aos elementos do DOM
            const form = document.getElementById('loanForm');
            const cpfInput = document.getElementById('cpf');
            
            const submitBtn = document.getElementById('submitBtn');
            const submitText = document.getElementById('submitText');
            const submitSpinner = document.getElementById('submitSpinner');
            
            const formView = document.getElementById('formView');
            const successView = document.getElementById('successView');
            const whatsappLinkBtn = document.getElementById('whatsappLink');
            const resetBtn = document.getElementById('resetBtn');

            // Número de WhatsApp (Código do país + Número)
            const WHATSAPP_NUMBER = "5598984134221";

            // Mapeamento dos motivos
            const purposeMap = {
                'construir': 'Construir',
                'reformar': 'Reformar',
                'divida': 'Pagar uma dívida',
                'veiculo': 'Comprar um veículo'
            };

            // Lógica da máscara do CPF
            cpfInput.addEventListener('input', (e) => {
                let value = e.target.value.replace(/\D/g, ''); 
                if (value.length > 11) value = value.slice(0, 11); 
                
                value = value.replace(/(\d{3})(\d)/, '$1.$2');
                value = value.replace(/(\d{3})(\d)/, '$1.$2');
                value = value.replace(/(\d{3})(\d{1,2})$/, '$1-$2');

                e.target.value = value;
            });

            // Lógica de Submissão do Formulário
            form.addEventListener('submit', (e) => {
                e.preventDefault();

                // Obter os valores do formulário
                const name = document.getElementById('name').value;
                const cpf = document.getElementById('cpf').value;
                const amount = document.getElementById('amount').value;
                const purpose = document.getElementById('purpose').value;

                // Alterar o estado do botão para "A carregar"
                submitBtn.disabled = true;
                submitText.classList.add('hidden');
                submitSpinner.classList.remove('hidden');

                // Simular processamento da API
                setTimeout(() => {
                    // Formatar os dados
                    const valorFormatado = Number(amount).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
                    const motivoFormatado = purposeMap[purpose];

                    // Criar mensagem
                    const mensagem = `Olá! Gostaria de fazer uma simulação de empréstimo.%0A%0A*Nome:* ${name}%0A*CPF:* ${cpf}%0A*Valor Desejado:* ${valorFormatado}%0A*Objetivo:* ${motivoFormatado}`;
                    const url = `https://api.whatsapp.com/send?phone=${WHATSAPP_NUMBER}&text=${mensagem}`;

                    // Configurar botão da tela de sucesso
                    whatsappLinkBtn.href = url;

                    // Alternar vistas
                    formView.classList.add('hidden');
                    formView.classList.remove('flex'); // Remove classe utilitária do Tailwind
                    
                    successView.classList.remove('hidden');
                    successView.classList.add('flex'); // Adiciona classe utilitária do Tailwind

                    // Restaurar botão para simulações futuras
                    submitBtn.disabled = false;
                    submitText.classList.remove('hidden');
                    submitSpinner.classList.add('hidden');

                    // Tentar abrir nova aba (pode ser bloqueado por pop-ups nativos do navegador)
                    window.open(url, '_blank');
                    
                }, 1500);
            });

            // Lógica para voltar à vista anterior
            resetBtn.addEventListener('click', () => {
                form.reset();
                successView.classList.add('hidden');
                successView.classList.remove('flex');
                
                formView.classList.remove('hidden');
                formView.classList.add('flex');
            });
        });
    </script>
</body>
</html>

```
