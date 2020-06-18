# Atributos de cada entidade do _Banco de Dados_
## Item
* id (incremental, ou seja, começa em 1 e a cada POST incrementa +1 ao id)
* nomeItem (string e não pode ser nula)
* descricao (string)
* unidade (string)
* quantidade (double)
* tipo (integer)
## Churras
* id (incremental, ou seja, começa em 1 e a cada POST incrementa +1 ao id)
* nomeChurras (string e não pode ser nula)
* local (string e não pode ser nula)
* descricao (string)
* hrInicio (time [HH:mm:ss], não pode ser nula)
* hrFim (time [HH:mm:ss])
* data (date [YYYY:MM:DD])
* convidados (integer)
* usuario_id (string, id do organizador do churrasco)
* churrasCode (string e não pode ser nula)
## Usuário
* id (string)
* nome (string e não pode ser nula)
* email (string e não pode ser nula)
* cidade (string e não pode ser nula)
* uf (string [XX], e não pode ser nula)
* pontoCarne (string)
* carnePreferida (string)
* bebidaFavorita (string)
* acompanhamentoFavorito (string)
* idade (integer e não pode ser nulo)
* quantidadeCome (integer)
# Tipos dos Itens
1. Vaca
2. Porco
3. Frango
4. Peixe
5. Exótico
6. Acompanhamentos
7. Bebidas
8. Bebidas Alcoólicas
9. Descartáveis
10. Utensílios
11. Utensílios Consumíveis
12. Diversão
13. Temperos