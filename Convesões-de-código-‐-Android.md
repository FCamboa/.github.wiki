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


## setups

- Usar `setupRecyclerView` para prepara lista
- Usar `setupToolbar` para adicionar evento do botão de navegaçção

```
private fun setupToolbar() {
        binding.toolbar.setNavigationOnClickListener { finish() }
    }
```

- Usar `setupListeners` para adicionar eventos dos botões da tela 


## AppBarLayout
Usar sequintes modelos

Sem SearchBar

```
    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:liftOnScrollColor="?attr/colorSurface">

        <com.google.android.material.appbar.CollapsingToolbarLayout
            style="?attr/collapsingToolbarLayoutLargeStyle"
            android:layout_width="match_parent"
            android:layout_height="?attr/collapsingToolbarLayoutLargeSize"
            app:contentScrim="?attr/colorSurface"
            app:layout_scrollFlags="scroll|exitUntilCollapsed|snap">

            <com.google.android.material.appbar.MaterialToolbar
                android:id="@+id/toolbar"
                android:layout_width="match_parent"
                android:layout_height="?attr/actionBarSize"
                android:background="@android:color/transparent"
                android:elevation="0dp"
                app:layout_collapseMode="pin"
                app:navigationIcon="@drawable/ic_back"
                app:title="@string/building" />

        </com.google.android.material.appbar.CollapsingToolbarLayout>

    </com.google.android.material.appbar.AppBarLayout>

```

Com SearchBar
```
    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:liftOnScrollColor="?attr/colorSurface">

        <com.google.android.material.appbar.CollapsingToolbarLayout
            style="?attr/collapsingToolbarLayoutLargeStyle"
            android:layout_width="match_parent"
            android:layout_height="?attr/collapsingToolbarLayoutLargeSize"
            app:contentScrim="?attr/colorSurface"
            app:layout_scrollFlags="scroll|exitUntilCollapsed|snap">

            <com.google.android.material.appbar.MaterialToolbar
                android:id="@+id/toolbar"
                android:layout_width="match_parent"
                android:layout_height="?attr/actionBarSize"
                android:background="@android:color/transparent"
                android:elevation="0dp"
                app:layout_collapseMode="pin"
                app:navigationIcon="@drawable/ic_back"
                app:title="@string/building" />

        </com.google.android.material.appbar.CollapsingToolbarLayout>

        <com.google.android.material.search.SearchBar
            android:id="@+id/search_bar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="@string/search_bar"/>

    </com.google.android.material.appbar.AppBarLayout>

    <com.google.android.material.search.SearchView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:layout_anchor="@id/search_bar" />

```

Deve ser filha dirata da Coordinator

Deve ter        

```
app:layout_behavior="@string/appbar_scrolling_view_behavior"
```

No layout que voce quer que causa o efeito (Recycler ou é um NestedScroll)


Koltin
Adapters
class ViewHolder(val binding: ItemListInformativeBinding) : RecyclerView.ViewHolder(binding.root)

private val dataSet: List<Informative> (No Parametro)

Colocar onItemClick apenas se necessario

## NestedScrollView ou ScrollView?

Usar NestedScrollView apenas quando houver RecyclerVier, caso contrario usar ScrollView

## Basico

Sempre usar binding
Sempre colocar string.xml



