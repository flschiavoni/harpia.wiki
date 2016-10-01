Campos Harpia

Os campos Harpias são uma coleção de componentes GTK 3.0 configuráveis a partir de um dicionário. Estes componentes servem para desenvolvimento rápido de formulários (GUI). A janela de propriedade dos plugins do Harpia é baseada nestes componentes.

Todos os campos Harpia são um Gtk.Box que possuem um Label e um campo de formulário. Os campos de formulário variam de tipo para tipo sendo que atualmente temos os seguintes tipos de campos:


# HARPIA_INT

Campo para valores inteiros. Utiliza um Gtk.SpinButton.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | 0 |
| lower | Menor valor do campo | 0 |
| upper | Maior valor do campo | 9223372036854775807 |
| step | Incremento do campo | 1 |
| page_inc | Incremento da página  | 10 |
| page_size | Tamanho da página | 10 |

# HARPIA_FLOAT

Campo para valores reais. Utiliza um Gtk.SpinButton.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | 0 |
| digits | Quantos dígitos decimais utilizar | 2 |
| lower | Menor valor do campo | 0 |
| upper | Maior valor do campo | 9223372036854775807 |
| step | Incremento do campo | 0.01 |
| page_inc | Incremento da página  | 10 |
| page_size | Tamanho da página | 10 |

# HARPIA_COMMENT

Campo para textos com várias linhas. Utiliza um Gtk.TextView. Ao contrário da maioria dos campos que são um HBOX, este campo é um VBOX e o label se encontra acima do campo texto.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |
| width  | largura do campo em pixel| 80 |
| height  | altura do campo em pixel | 50 |


# HARPIA_CHECK

Campo para valores booleanos. Utiliza um Gtk.Switch.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | False |

# HARPIA_COLOR

Campo para seleção de cor. Utiliza um Gtk.ColorSelectionDialog.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | #ffff00000000 |

# HARPIA_COMBO

Campo para seleção de múltiplas escolhas. Utiliza um Gtk.ComboboxText.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor selecionado para o campo | - |
| values | Possíveis valores para o combobox separados por vírgula | [] |

# HARPIA_STRING

Campo para textos com uma linha. Utiliza um Gtk.Entry.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |
| maxlength  | Tamanho máximo do campo | 0 (Sem limite) |

# HARPIA_OPEN_FILE

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |

# HARPIA_SAVE_FILE

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |

<a name="myfootnote1">1</a>: Plugins do Harpia possuem os campos value preenchidos automaticamente a partir da propriedade da classe com o mesmo nome do campo.