
# NOT Gate

## Description

The NOT gate implements the function described in truth table, considering input x and output y:

|  x  |  y  |
|-----|-----|
|  0  |  1  |
|  1  |  0  |


## Building AND Gate component in gcg

Para criar componentes básicos, como neste exemplo uma porta NOT, pode ser utilizado o comando _make new_. Note que denominamos o projeto de _inversor_ pelo fato do componente ter duas entradas, valor esse passado para o _make_ na variável PROJECT e a arquitetura para esse elemento básico foi definida como lógica, por meio da variável ARCH.

### Make command to build NOT gate
```bash
make new PROJECT=inversor ARCH=logic IN=x OUT=y
```

Verificando a estrutura do projeto, pode-se ver que foram criados o arquivo da entidade no diretório src e do teste no diretório testbench. 
O [Código](#cod_inversor) VHDL gerado para a entidade inversor foi criado, sendo necessário somente colocarmos o tipo das variáveis e a expressão lógica ( y <= not a;) que gera o resultado descrito na tabela verdade.

<a name="cod_inversor"/a>
```vhdl
-- Projeto gerado via script.
-- Data: Sex,30/12/2011-23:36:18
-- Autor: rogerio
-- Comentario: Descrição da Entidade: inversor.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;
 
entity inversor is
	port (a: in std_logic; y: out std_logic);
end inversor;
 
architecture logica of inversor is
  
  
begin
  -- Comandos.
  y <= not a;  
end logica;

```

No diretorio testbench foi criado o arquivo _inversor\_tb.vhd_ que é o testbench para a entidade inversor, conforme podemos ver no [Código](#cod_inversor_tb), novamente alteramos type para _std\_logic_ e criamos os casos de teste.

<a name="cod_inversor_tb"/a>
```vhdl
-- Testebench gerado via script.
-- Data: Sex,30/12/2011-23:36:18
-- Autor: rogerio
-- Comentario: Teste da entidade inversor.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;

entity inversor_tb is
end inversor_tb;

architecture logica of inversor_tb is
  --  Declaração do componente.
  component inversor
	port (a: in std_logic; y: out std_logic);
  end component;
  --  Especifica qual a entidade está vinculada com o componente.
  for inversor_0: inversor use entity work.inversor;
      signal s_t_a, s_t_y: std_logic;
  begin
    --  Instanciação do Componente.
	--  port map (<<p_in_1>> => <<s_t_in_1>>)
	inversor_0: inversor port map ( a=>s_t_a, y=>s_t_y);

    --  Processo que faz o trabalho.
    process
		-- Um registro é criado com as entradas e saídas da entidade.
		-- (<<entrada1>>, <<entradaN>>, <<saida1>>, <<saidaN>>)
		type pattern_type is record
			-- entradas.
			 vi_a: std_logic;
			-- saídas.
			 vo_y: std_logic;
		end record;

		--  Os padrões de entrada que são aplicados (injetados) às entradas.
		type pattern_array is array (natural range <>) of pattern_type;
		-- Casos de teste.
		constant patterns : pattern_array :=
		(
			('0', '1'),
			('1', '0'),
			('0', '1'),
			('0', '1'),
			('1', '0'),
			('1', '0')
		);
		begin
		--  Checagem de padrões.
		for i in patterns'range loop
			--  Injeta as entradas.
			s_t_a <= patterns(i).vi_a;
			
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

Executando os comandos make apresentado no Código, se tudo estiver correto, a entidade inversor será analisada e compilada e o teste será executado e no final será apresentado a tela do [gtkwave](http://gtkwave.sourceforge.net) com o diagrama de tempo (forma de onda).

## Comando para executar o testbench da entidade inversor.

```bash
make compile TESTBENCH=inversor_tb
make run TESTBENCH=inversor_tb
make view TESTBENCH=inversor_tb
```

```bash
make all TESTBENCH=inversor_tb
```

O diagrama do resultado pode ser visualizado na [Figura](#fig_gtw_inversor).

<a name="fig_gtw_inversor"/a>

![](https://github.com/rogerioag/gcg/blob/master/tutorial/figuras/gtw_inversor.png)
