Neste tutorial, irei listar Livros e exibir os campos: Título, Autor e Quantidade de páginas.

## 1 - Estrutura dos arquivos:
```
 [app]  
   | [java]  
   |   |_ br.com.listalivros  
   |      |_ LivrosAdapter.java  
   |      |_ MainActivity.java  
   |      |_ Livro.java  
   | [res]  
   |   |_ layout  
   |      |_ activity_main.xml  
   |      |_ item_livro_layout.xml  
```

## 2 - O objeto Livro.java

``` java
public class Livro {  
    private Long id;  
    private String autor;  
    private String titulo;  
    private String qtdPaginas;  

    // Crie também os Gets and Sets para cada campo
    // Dica: Aperte Alt+Insert e escolha a opção: Getter and Setter
}
```

## 3 - Vamos começar! Importando a dependência do RecyclerView
Infelizmente o RecyclerView não está pronto para uso no código, ou seja, como ele é um componente recente, temos que baixá-lo colocando sua url no arquivo `build.gradle (app)`:

``` gradle
// Procure o bloco (dependencies) e coloque a dependência junto com as outras
dependencies {
    compile 'com.android.support:recyclerview-v7:25.1.1' // copie apenas esta linha
}
```
Clique em `Sync now` e espere o AdroidStudio baixar o RecyclerView.

## 4 - Agora sim, tudo pronto!
Se não houver nenhuma pendência podemos partir para o arquivo: `activity_main.xml`  
_Obs.: Se não souber onde está um arquivo, aperte duas vezes o SHIFT e digite o nome do arquivo que ele listará documentos relacionados ao nome digitado_

``` xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    tools:context="br.com.listalivros.MainActivity">

    <android.support.v7.widget.RecyclerView
        android:id="@+id/rcv_livros"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</LinearLayout>

```

Agora referenciamos o RecyclerView do XML no arquivo JAVA (MainActivity.java):
``` java
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.RecyclerView;

public class MainActivity extends AppCompatActivity {

    private RecyclerView rcvLivros;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        rcvLivros = (RecyclerView) findViewById(R.id.rcv_livros);
    }
}
```

Isso é tudo por agora, mais tarde voltaremos para este arquivo.

## 5 - Um pouco de "Radicalismo" vai bem!
Bom, agora vem a parte em que criamos o layout que vai representar os objetos da lista. Vale lembrar que só é necessário criar UM arquivo, pois ele será redesenhado com novas informações a cada novo item da lista. Vejamos:

``` xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:id="@+id/item_livro_nome"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Livro teste" />

    <TextView
        android:id="@+id/item_livro_autor"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Autor do Livro" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="16dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Quantidade de paginas:" />

        <TextView
            android:id="@+id/item_livro_qtd_paginas"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="4dp"
            android:layout_marginStart="4dp"
            android:text="200" />
    </LinearLayout>

</LinearLayout>
```
Tudo pronto, agora é hora de criar o responsável por colocar o layout acima em cada linha do nosso RecyclerView;

## 5 - É hora de criarmos o Adapter!
Pense o adapter como um operário que empilha produtos. Se ele recebe uma lista com 10 produtos, ele irá:  
* Esperar o caminhão com os produtos chegar;  
* Retirar os produtos do caminhão empilhá-los no armazém.  
Confesso que na prática não é tão simples mas vamos fazer passo-a-passo para facilitar o entendimento

### 5.1 - Crie a classe LivroAdapter:
``` java
public class LivroAdapter {
    // Por enquanto, vazia
}
```
Dentro do Adapter crie o ViewHolder. Ele nos auxiliará na hora de referenciar as views do arquivo item_livro_layout.xml:
``` java
public class LivroAdapter {
    
    public class LivroViewHolder extends RecyclerView.ViewHolder{

        public LivroViewHolder(View itemView) {
            super(itemView);
        }
    }
}
```
Agora vamos transformar nosso LivroAdapter em um verdadeiro adapter. Como? Basta extender da classe própria do Recclerview, a RecyclerView.Adapter<>. Vejamos:

``` java
public class LivroAdapter extends RecyclerView.Adapter<LivroAdapter.LivroViewHolder> {
    // Conteúdo omitido...
}
```
O RecyclerView.Adapter<> recebe dentro dos "< >" o ViewHolder que você criou. Assim ele poderá gerenciar cada layout que ele criou para colocar no recyclerview. Agora devemos implemetar os métodos obrigatórios para o seu bom funcionamento, são eles:  
``` java
    @Override
    public LivroViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        return null;
    }

    @Override
    public void onBindViewHolder(LivroViewHolder holder, int position) {

    }

    @Override
    public int getItemCount() {
        return 0;
    }
```
Estes três métodos farão a mágica acontecer! Nosso adapter está quase pronto, vejamos como ficou:
``` java
public class LivroAdapter extends RecyclerView.Adapter<LivroAdapter.LivroViewHolder> {
    @Override
    public LivroViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        return null;
    }
    @Override
    public void onBindViewHolder(LivroViewHolder holder, int position) {
        // nada por enquanto
    }
    @Override
    public int getItemCount() {
        return 0;
    }
    public class LivroViewHolder extends RecyclerView.ViewHolder{
        public LivroViewHolder(View itemView) {
            super(itemView);
        }
    }
}
``` 

### 5.2 Adicionando algumas engrenagens e parafusos!
Ok, o Adapter faz mágica mas ele não o fará até colocarmos o que é pra ser feito dentro dele! Então mãos a obra!  
1. Referencie as views do `item_livro_layout.xml` no `LivroViewHolder`:
``` java
public class LivroViewHolder extends RecyclerView.ViewHolder{
    private TextView txtTitulo, txtAutor, txtQtdPaginas;
    public LivroViewHolder(View itemView) {
        super(itemView);
        txtTitulo = (TextView) itemView.findViewById(R.id.item_livro_titulo);
        txtAutor = (TextView) itemView.findViewById(R.id.item_livro_autor);
        txtQtdPaginas = (TextView) itemView.findViewById(R.id.item_livro_qtd_paginas);
    }
}
```
2. Agora faremos 3 coisas: 
    1. Adicinamos um campo `listaDeLivros` que iremos passar para o recyclerview;
    2. Criamos um construtor para receber a lista de livros;
    3. Instanciamos o nosso LivroViewHolder no método `onCreateViewHolder`, assim o adapter pode passar os valores da lista para as views no método `onBindViewHolder`:
``` java
private Livro[] listaDeLivros;

/**
 * Usaremos este Construtor para passar a lista que será usada para povoar o recyclerview
 *
 * @param novaLista Nova lista para ser renderizada
 */
public LivroAdapter(Livro[] novaLista) {
    listaDeLivros = novaLista;
}

@Override
public LivroViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
    // Na linha abaixo passamos o Layout de cada item que será encaixado na lista
    View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.item_livro_layout, parent, false);
    // Na linha abaixo instanciamos (damos vida) o LivroViewHolder
    LivroViewHolder vh = new LivroViewHolder(view);
    // Na linha abaixo passamos o LivroViewHolder para o Adapter
   return vh;
}

// Outros métodos abaixo...
```
3. Hora de passar os valores para as views e dizer quantos itens temos na lista de livros:
``` java
@Override
public void onBindViewHolder(LivroViewHolder holder, int position) {
    final Livro livro = listaDeLivros[position];
    holder.txtTitulo.setText(livro.getTitulo());
    holder.txtAutor.setText(livro.getAutor());
    holder.txtQtdPaginas.setText(livro.getQtdPaginas());
}

@Override
public int getItemCount() {
    // length = comprimento (no nosso caso: a quantidade de livros da lista)
    return listaDeLivros.length;
}
```
Tudo pronto, ufa! Imagina se nós tivéssemos mais views! Bom, agora voltaremos para a MainActivity!

## 6 - Conectando uma coisa com a outra!
Nesse momento vamos conectar o recyclerView ao adapter. Abra a `MainActivity` e altere o `onCreate`, vejamos:

``` java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    rcvLivros = (RecyclerView) findViewById(R.id.rcv_livros);
        
    Livro[] novaLista = getListaDeLivros(); // Esse "getListaDeLivros" é um método que cria vários livros.
    LivroAdapter adapter = new LivroAdapter(novaLista);
      
    // O LinearLayoutManager e um auxiliar do recyclerview, ele ajuda a direcionar os itens dentro do recyclerview
    LinearLayoutManager llm = new LinearLayoutManager(this, LinearLayoutManager.VERTICAL, false);
        
    // Passo o adapter para o recyclerView
    rcvLivros.setAdapter(adapter);
    rcvLivros.setLayoutManager(llm);
}

/**
 * Retorna uma lista de livros com titulos malucos, aqui eu criei apenas 2 livros para o tutorial
 * não ficar extenso
 *
 * @return a crazy book list
 */
public Livro[] getListDeLivros() {
    Livro[] listDeLivros = new Livro[10];
    Livro livro = new Livro();

    livro.setAutor("Felipe Costa");
    livro.setQtdPaginas("130");
    livro.setTitulo("Ensinando android básico no github");
    listDeLivros[0] = livro;

    /* Copie o bloco abaixo se quiser que apareça mais livros */
    livro = new Livro();
    livro.setAutor("Lucas ZXSCS");
    livro.setQtdPaginas("175");
    livro.setTitulo("Ensinando android básico no github 2");
    listDeLivros[1] = livro;  // A cada livro novo, aumente o número da posição no vetor
    
    // O comando abaixo deve ser o último, não coloque livros após ele!!
    return listDeLivros;
}
```
## 7 - Considerações finais
Bom, é isso pessoal. Quando executarem o projeto, verão que será mostrado uma lista simples. O intuito deste tutorial é ficar como guia de consulta rápida. Podemos fazer coisas incríveis com o recyclerview e em breve espero poder fazer um tutorial mais avançado. Abraço e bons códigos!