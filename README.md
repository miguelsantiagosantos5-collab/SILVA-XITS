# SILVA XITS — Windows 11 x64

Interface externa em C++/Dear ImGui com tema preto e vermelho. Inclui launcher simples para localizar/iniciar `Multi Theft Auto.exe`, detectar se o processo está aberto e salvar preferências locais.

Os controles Aim/ESP desta versão são apenas preferências demonstrativas da interface. O projeto não lê nem altera memória do MTA, não injeta código, não automatiza mira e não implementa bypass de anti-cheat.

## Gerar o executável automaticamente (sem instalar ferramentas no PC)

1. Crie uma conta no GitHub, se ainda não tiver: https://github.com
2. Crie um repositório novo chamado `SILVA-XITS`.
3. Envie todos os arquivos desta pasta para o repositório, mantendo a pasta `.github/workflows`.
4. Abra a aba **Actions** do repositório.
5. Se aparecer um aviso, clique em **I understand my workflows, go ahead and enable them**.
6. Abra o workflow **Build SILVA XITS (Windows x64)** e clique em **Run workflow**. Também executa automaticamente quando você envia arquivos para `main` ou `master`.
7. Quando terminar com o status verde, abra a execução e baixe o artefato **SILVA-XITS-Windows-x64**. Dentro do ZIP estará `SILVA_XITS.exe`.

## Compilar localmente

Requisitos: Visual Studio 2022 com workload **Desktop development with C++**, CMake 3.24+ e internet na primeira configuração.

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release
```

Executável: `build\\Release\\SILVA_XITS.exe`.
