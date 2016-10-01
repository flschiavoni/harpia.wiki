Campos Harpia

Todos os campos Harpia são um Gtk.Box que possuem um Label e um campo de formulário. O campo de formulário varia de tipo para tipo. Todos os campos utilizam 

# HARPIA_INT

Campo para valores inteiros. Utiliza um Gtk.SpinButton.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | Vazio |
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
| name  | Label do campo | Vazio |

# HARPIA_COLOR

Campo para seleção de cor. Utiliza um Gtk.ColorSelectionDialog.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | Vazio |

# HARPIA_COMBO

Campo para seleção de múltiplas escolhas. Utiliza um Gtk.ComboboxText.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | Vazio |
| values | Possíveis valores para o combobox separados por vírgula | [] |

# HARPIA_COMMENT

Campo para textos com várias linhas. Utiliza um Gtk.TextView.

| campo | função | default |
| :---: | :---: | :---: |
| name  | Label do campo | Vazio |



<a name="myfootnote1">1</a>: Footnote content goes here