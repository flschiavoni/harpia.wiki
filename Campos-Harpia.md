Campos Harpia

Os campos Harpias são uma coleção de componentes GTK 3.0 configuráveis a partir de um dicionário. Estes componentes servem para desenvolvimento rápido de formulários (GUI). As janelas de propriedades do Harpia é baseada nestes componentes.

Todos os campos Harpia são um Gtk.Box que possuem um Label e um campo de formulário. Os campos de formulário variam de tipo para tipo sendo que atualmente temos os seguintes tipos de campos:


# HARPIA_INT

Campo para valores inteiros. Utiliza um Gtk.SpinButton.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | 0 |
| lower | Menor valor do campo | 0 |
| upper | Maior valor do campo | sys.maxint (9223372036854775807) |
| step | Incremento do campo | 1 |
| page_inc | Incremento da página  | 1 |
| page_size | Tamanho da página | 1 |

# HARPIA_CHECK

Campo para valores booleanos. Utiliza um Gtk.Switch.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | 0 |

# HARPIA_COLOR

Campo para seleção de cor. Utiliza um Gtk.ColorSelectionDialog.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | 0 |

# HARPIA_COMBO

Campo para seleção de múltiplas escolhas. Utiliza um Gtk.ComboboxText.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor selecionado para o campo | - |
| values | Possíveis valores para o combobox separados por vírgula | [] |

# HARPIA_COMMENT

Campo para textos com várias linhas. Utiliza um Gtk.TextView.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |

# HARPIA_STRING

Campo para textos com uma linha. Utiliza um Gtk.Entry.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | "" |
| value<sup>[1](#myfootnote1)</sup> | Valor para o campo | "" |
| maxlength  | Tamanho máximo do campo | 0 (Sem limite) |


<a name="myfootnote1">1</a>: Plugins do Harpia possuem os campos value preenchidos automaticamente a partir da propriedade da classe com o mesmo nome do campo.