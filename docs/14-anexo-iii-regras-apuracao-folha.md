<div style="display: flex; justify-content: flex-end; align-items: center; gap: 8px; margin: 10px 0;">
 <span style="font-size: 14px; color: #555; font-weight: bold;">Tamanho do texto:</span>
 <button onclick="diminuirFonte()" title="Diminuir texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A-</button>
 <button onclick="resetarFonte()" title="Tamanho normal" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A</button>
 <button onclick="aumentarFonte()" title="Aumentar texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A+</button>
 
<button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 6px 16px; border: none; border-radius: 5px; font-size: 14px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2); margin-left: 10px;">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>

# Anexo III. Regras de apuração da folha de pagamento

Estas regras produzem as medianas do Passo 3. Elas são a diferença entre um CCR defensável e um número que não resiste à primeira conferência.

## O que entra e o que sai

| Componente | Regra | Referência federal (SIAPE) |
| :--- | :--- | :--- |
| **Remuneração** | Rendimentos brutos, e não o valor líquido do contracheque | Grupo 3.3.1 |
| **Benefícios** | Alimentação, transporte, saúde, pré-escolar e respectivos retroativos, somados por servidor antes de calcular a mediana | Grupo 3.3.3.9.0, contas 08, 46, 49, 92.46, 92.93 e 93 |
| **Descontos** | Excluídos integralmente, porque o modelo mede o custo para o empregador, não a renda do servidor | Grupo 2 (contribuição do servidor, imposto de renda, consignações) |
| **Encargos patronais** | Contribuições efetivamente recolhidas no ano, divididas pela base remuneratória, apuradas por unidade | RPPS e Funpresp |

## Tratamento dos registros

| Situação | Procedimento |
| :--- | :--- |
| **Servidor com menos de doze meses ativos** | Anualize antes de qualquer filtro: valor acumulado dividido pelos meses ativos e multiplicado por doze. Aplica-se à remuneração e aos benefícios. |
| **Vínculo residual e erro de extração** | Depois de anualizar, exclua os registros com remuneração anual abaixo do piso de inclusão. No levantamento federal o piso foi de R$ 19.452,00, equivalentes a R$ 1.621,00 mensais, definido por inspeção da distribuição e não por norma. Registre o piso adotado na declaração de premissas, com a quantidade de registros que ele excluiu. |
| **Servidor sem cargo declarado** | Inclua quando lotado em unidade executora. Excluí-lo enviesaria o cálculo contra a massa operacional. |
| **Servidor que acumula perfis** | Replique em uma linha por perfil, porque cada perfil é um recurso autônomo, e preserve a contagem de servidores únicos na linha de totais. |
| **Benefício não recebido** | Não entra no cálculo. A mediana do benefício é condicionada a quem recebe valor positivo. Incluir os zeros rebaixaria o estimador, porque a ausência decorre de não elegibilidade ou de opção pessoal, e não de o benefício ser menor. |
| **Autoridade Competente e pools de um servidor** | Use o valor individual, não a mediana. Registre que as medidas de dispersão não são calculáveis e trate o valor como de incerteza máxima. |

<br>
<div style="text-align: right; margin: 10px 0;">
 <button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 10px 20px; border: none; border-radius: 5px; font-size: 16px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2);">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>
