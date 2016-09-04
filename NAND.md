
# NAND Gate

<wiki:toc max_depth="2" />

## Description

The NAND gate implements the function described in truth table, considering inputs (x, y) and output (z):

|  x  |  y  |  z  |
|-----|-----|-----|
|  0  |  0  |  1  |
|  0  |  1  |  1  |
|  1  |  0  |  1  |
|  1  |  1  |  0  |


## Building NAND Gate component in _gcg_

Para criar componentes básicos, como neste exemplo uma porta NAND, pode ser utilizado o comando _make new_. Note que denominamos o projeto de _nand2_ pelo fato do componente ter duas entradas, valor esse passado para o _make_ na variável PROJECT e a arquitetura para esse elemento básico foi definida como lógica, por meio da variável ARCH.

### Make command to build NAND gate
```bash
make new PROJECT=nand2 ARCH=logic IN=x,y OUT=z
```

Verificando a estrutura do projeto, pode-se ver que foram criados o arquivo da entidade no diretório src e do teste no diretório testbench. 
O [Código](#cod_nand2) VHDL gerado para a entidade _nand2_ foi criado, sendo necessário somente colocarmos o tipo das variáveis e a expressão lógica (z <= x nand y) que gera o resultado descrito na tabela verdade.

<a name="cod_nand2"/a>
```vhdl
-- Projeto gerado via script.
-- Data: Sex,30/12/2011-14:41:09
-- Autor: rogerio
-- Comentario: Descrição da Entidade: nand2.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;
 
entity nand2 is
  port (x, y: in std_logic; z: out std_logic);
end nand2;
 
architecture logic of nand2 is
  
begin
  -- Comandos.
  z <= x and y;
end logic;
```

No diretorio testbench foi criado o arquivo nand2\_tb.vhd que é o testbench para a entidade nand2, conforme podemos ver no [Código](#cod_nand2_tb), novamente alteramos type para std\_logic e criamos os casos de teste.

<a name="cod_nand2_tb"/a>
```vhdl
-- Testebench gerado via script.
-- Data: Sex,30/12/2011-14:41:09
-- Autor: rogerio
-- Comentario: Teste da entidade nand2.
 
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;

entity nand2_tb is
end nand2_tb;

architecture logic of nand2_tb is
  --  Declaração do componente.
  component nand2
  port (x, y: in std_logic; z: out std_logic);
  end component;
  --  Especifica qual a entidade está vinculada com o componente.
  for nand2_0: nand2 use entity work.nand2;
      signal s_t_x, s_t_y, s_t_z: std_logic;
  begin
    --  Instanciação do Componente.
  --  port map (<<p_in_1>> => <<s_t_in_1>>)
  nand2_0: nand2 port map ( x=>s_t_x, y=>s_t_y, z=>s_t_z);

    --  Processo que faz o trabalho.
    process
    -- Um registro é criado com as entradas e saídas da entidade.
    -- (<<entrada1>>, <<entradaN>>, <<saida1>>, <<saidaN>>)
    type pattern_type is record
      -- entradas.
       vi_x, vi_y: std_logic;
      -- saídas.
       vo_z: std_logic;
    end record;

    --  Os padrões de entrada que são aplicados (injetados) às entradas.
    type pattern_array is array (natural range <>) of pattern_type;
    -- Casos de teste.
    constant patterns : pattern_array :=
    (
      ('0', '0', '1'),
      ('0', '1', '1'),
      ('1', '0', '1'),
      ('1', '1', '0')
    );
    begin
    --  Checagem de padrões.
    for i in patterns'range loop
      --  Injeta as entradas.
      s_t_x <= patterns(i).vi_x;
      s_t_y <= patterns(i).vi_y;
      
      --  Aguarda os resultados.
      wait for 1 ns;
      --  Checa o resultado com a saída esperada no padrão.
      assert s_t_z = patterns(i).vo_z report "Valor de s_t_z não confere com o resultado esperado." severity error;
      
    end loop;
    assert false report "Fim do teste." severity note;
    --  Wait forever; Isto finaliza a simulação.
    wait;
  end process;
end logic;
```

## Compiling, Running and Viewing results

Executando os comandos make apresentado no Código, se tudo estiver correto, a entidade _nand2_ será analisada e compilada e o teste será executado e no final será apresentado a tela dog [gtkwave](http://gtkwave.sourceforge.net) com o diagrama de tempo (forma de onda).

## Comando para executar o testbench da entidade nand2.

```bash
make compile TESTBENCH=nand2_tb
make run TESTBENCH=nand2_tb
make view TESTBENCH=nand2_tb
```

```bash
make all TESTBENCH=nand2_tb
```

O diagrama do resultado pode ser visualizado na [Figura](#fig_gtw_nand2)

<a name="fig_gtw_nand2"/a>
![](images/gtw_nand2.png)
