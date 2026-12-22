# Projeto
Loja online que consome a API pública DummyJSON (https://dummyjson.com).
Pastas: apresentacao/ (HTML, CSS e JS puro), client/ (React com Vite), docs/ (manual, proposta e enunciado; só local, não vai para o Git; consultar, não alterar).
Não há servidor próprio: o browser chama a DummyJSON diretamente.

# Regras
- No client/: JavaScript (ES modules), sem TypeScript. Na apresentacao/: JavaScript clássico em script.js (sem import/export).
- Código simples, sem bibliotecas desnecessárias (só react-router-dom no client).
- Textos da interface em português de Portugal.
- Componentes reutilizáveis em client/src/components, páginas em client/src/pages, contextos em client/src/context.
- Os pedidos à API ficam em client/src/api/ (um ficheiro por recurso), nunca espalhados pelos componentes.
- Estados de carregamento, vazio e erro em todas as listagens.
- A DummyJSON simula as escritas (POST, PUT, DELETE não guardam nada). Depois de uma escrita com sucesso, atualizar o estado local.
- Acessibilidade: HTML semântico, labels em todos os campos, foco visível, contraste suficiente, atributos ARIA onde fizer falta.
- Não criar nem alterar ficheiros fora do que for pedido, nem fora da pasta indicada no pedido (apresentacao/ ou client/).
- Não fazer git commit nem git push: faço eu.
- Carrinho: PUT e DELETE só sobre o carrinho existente devolvido por GET /carts/user/{id}, nunca sobre um carrinho criado com POST /carts/add.
- Seguir o checkpoint pedido do docs/MANUAL_PROJETO.txt, um de cada vez.
- No fim de cada checkpoint, acrescentar uma linha ao REGISTO_IA.md (formato da tabela), sem apagar as existentes.

# Formato de cada produto
{ id, title, thumbnail, price, discountPercentage, category, rating }