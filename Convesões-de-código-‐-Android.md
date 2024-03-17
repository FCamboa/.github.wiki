# Combinados

## Item do RecyclerView

## CardView
android:layout_marginVertical="4dp"

### Layout dentro do CardView
```
android:layout_margin="16dp"
```

TextViews dentro do Layout
android:layout_marginBottom="8dp" (Verifcar necessidade, caso tenha outra TextView embaixo)


Textos
style="@style/TextAppearance.Material3.<O estilo que quiser>"

Primeiro TextView de itens de Lista
style="@style/TextAppearance.Material3.TitleMedium"

Segundo em diante de itens de Lista
style="@style/TextAppearance.Material3.LabelLarge"

Subtitulos de Telas
style="@style/TextAppearance.Material3.TitleMedium"


Botões
Deixar padrões

Usar LinearLayoutCompat ao inves de LinearLayout


AppBarLayout
Usar modelo da activity_building_info.xml (Aguardar o PR)

Deve ser filha dirata da Coordinator

Deve ter        app:layout_behavior="@string/appbar_scrolling_view_behavior"

No layout que voce quer que causa o efeito (Recycler ou é um NestedScroll)


Koltin
Adapters
class ViewHolder(val binding: ItemListInformativeBinding) : RecyclerView.ViewHolder(binding.root)

private val dataSet: List<Informative> (No Parametro)

Colocar onItemClick apenas se necessario


Basico

Sempre usar binding
Sempre colocar string.xml



