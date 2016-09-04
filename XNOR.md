
# XNOR Gate

## Description

The XNOR gate implements the function described in truth table, considering inputs (x, y) and output (z):

|  x  |  y  |  z  |
|-----|-----|-----|
|  0  |  0  |  1  |
|  0  |  1  |  0  |
|  1  |  0  |  0  |
|  1  |  1  |  1  |


## Building XNOR Gate component in gcg

Para criar componentes básicos, como neste exemplo uma porta XNOR, pode ser utilizado o comando _make new_. Note que denominamos o projeto de _xnor2_ pelo fato do componente ter duas entradas, valor esse passado para o _make_ na variável PROJECT e a arquitetura para esse elemento básico foi definida como lógica, por meio da variável ARCH.

### Make command to build XNOR gate
```bash
make new PROJECT=xnor2 ARCH=logic IN=x,y OUT=z
```

Verificando a estrutura do projeto, pode-se ver que foram criados o arquivo da entidade no diretório src e do teste no diretório testbench. 
O [Código](#cod_xnor2) VHDL gerado para a entidade xnor2 foi criado, sendo necessário somente colocarmos o tipo das variáveis e a expressão lógica (z <= x xnor y) que gera o resultado descrito na tabela verdade.

<a name="cod_xnor2"/a>
```vhdl
-- Projeto gerado via script.
-- Data: Sáb,31/12/2011-01:19:09
-- Autor: rogerio
-- Comentario: Descrição da Entidade: xnor2.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;
 
entity xnor2 is
	port (a, b: in std_logic; y: out std_logic);
end xnor2;
 
architecture logica of xnor2 is
  
  
begin
  -- Comandos.
  y<= a xnor b;  
end logica;
```

No diretorio testbench foi criado o arquivo xnor2\_tb.vhd que é o testbench para a entidade xnor2, conforme podemos ver no [Código](cod_xnor2_tb), novamente alteramos type para std\_logic e criamos os casos de teste.

<a name="cod_xnor2_tb"/a>
```vhdl
-- Testebench gerado via script.
-- Data: Sáb,31/12/2011-01:19:09
-- Autor: rogerio
-- Comentario: Teste da entidade xnor2.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;

entity xnor2_tb is
end xnor2_tb;

architecture logica of xnor2_tb is
  --  Declaração do componente.
  component xnor2
	port (a, b: in std_logic; y: out std_logic);
  end component;
  --  Especifica qual a entidade está vinculada com o componente.
  for xnor2_0: xnor2 use entity work.xnor2;
      signal s_t_a, s_t_b, s_t_y: std_logic;
  begin
    --  Instanciação do Componente.
	--  port map (<<p_in_1>> => <<s_t_in_1>>)
	xnor2_0: xnor2 port map ( a=>s_t_a, b=>s_t_b, y=>s_t_y);

    --  Processo que faz o trabalho.
    process
		-- Um registro é criado com as entradas e saídas da entidade.
		-- (<<entrada1>>, <<entradaN>>, <<saida1>>, <<saidaN>>)
		type pattern_type is record
			-- entradas.
			 vi_a, vi_b: std_logic;
			-- saídas.
			 vo_y: std_logic;
		end record;

		--  Os padrões de entrada que são aplicados (injetados) às entradas.
		type pattern_array is array (natural range <>) of pattern_type;
		-- Casos de teste.
		constant patterns : pattern_array :=
		(
			('0', '0', '1'),
			('0', '1', '0'),
			('1', '0', '0'),
			('1', '1', '1')
		);
		begin
		--  Checagem de padrões.
		for i in patterns'range loop
			--  Injeta as entradas.
			s_t_a <= patterns(i).vi_a;
			s_t_b <= patterns(i).vi_b;
			
			--  Aguarda os resultados.
			wait for 1 ns;
			--  Checa o resultado com a saída esperada no padrão.
			assert s_t_y = patterns(i).vo_y	report "Valor de s_t_y não confere com o resultado esperado." severity error;
			
		end loop;
		assert false report "Fim do teste." severity note;
		--  Wait forever; Isto finaliza a simulação.
		wait;
	end process;
end logica;
```

## Compiling, Running and Viewing results

Executando os comandos make apresentado no Código, se tudo estiver correto, a entidade xnor2 será analisada e compilada e o teste será executado e no final será apresentado a tela do [gtkwave](http://gtkwave.sourceforge.net) com o diagrama de tempo (forma de onda).

## Comando para executar o testbench da entidade and2.

```bash
make compile TESTBENCH=xnor2_tb
make run TESTBENCH=xnor2_tb
make view TESTBENCH=xnor2_tb
```

```bash
make all TESTBENCH=xnor2_tb
```

O diagrama do resultado pode ser visualizado na [Figura](#fig_gtw_xnor2).

<a name="fig_gtw_xnor2"/a>
![](https://github.com/rogerioag/gcg/blob/master/tutorial/figuras/gtw_xnor2.png)
