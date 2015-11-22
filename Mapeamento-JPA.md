Mapeamento das classes referentes as entidades do banco de dados.


## Classe Biblioteca: ##

```java
import java.io.Serializable;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;

@Entity
@Table(name = "biblioteca")
public class Biblioteca implements Serializable{

	private static final long serialVersionUID = 1L;

	@Id
	@Column(name = "bibliotecaid")
	@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "biblioteca_bibliotecaid_seq")
	@SequenceGenerator(name = "biblioteca_bibliotecaid_seq", sequenceName = "biblioteca_bibliotecaid_seq", allocationSize = 1)
	private Long bibliotecaId;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "usuarioid")
	private Usuario usuario;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "classificacaoid")
	private ClassificacaoBiblioteca classificacaoBiblioteca;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "tipoid")
	private TipoBiblioteca tipoBiblioteca;

	@Column(name = "nome", nullable = false, length = 100)
	private String nome;

	@Column(name = "desejado", nullable = false)
	private boolean desejado;

	public Long getBibliotecaId() {
		return bibliotecaId;
	}

	public void setBibliotecaId(Long bibliotecaId) {
		this.bibliotecaId = bibliotecaId;
	}

	public Usuario getUsuario() {
		return usuario;
	}

	public void setUsuario(Usuario usuario) {
		this.usuario = usuario;
	}

	public ClassificacaoBiblioteca getClassificacaoBiblioteca() {
		return classificacaoBiblioteca;
	}

	public void setClassificacaoBiblioteca(
			ClassificacaoBiblioteca classificacaoBiblioteca) {
		this.classificacaoBiblioteca = classificacaoBiblioteca;
	}

	public TipoBiblioteca getTipoBiblioteca() {
		return tipoBiblioteca;
	}

	public void setTipoBiblioteca(TipoBiblioteca tipoBiblioteca) {
		this.tipoBiblioteca = tipoBiblioteca;
	}

	public String getNome() {
		return nome;
	}

	public void setNome(String nome) {
		this.nome = nome;
	}

	public boolean isDesejado() {
		return desejado;
	}

	public void setDesejado(boolean desejado) {
		this.desejado = desejado;
	}

}
```


## Classe ClassificacaoBiblioteca: ##

```java
import java.io.Serializable;
import java.util.Set;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.OneToMany;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;

@Entity
@Table(name = "classificacao_biblioteca")
public class ClassificacaoBiblioteca implements Serializable {

	private static final long serialVersionUID = 1L;

	@Id
	@Column(name = "classificacaoid")
	@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "classificacao_biblioteca_classificacaoid_seq")
	@SequenceGenerator(name = "classificacao_biblioteca_classificacaoid_seq", sequenceName = "classificacao_biblioteca_classificacaoid_seq", allocationSize = 1)
	private Long classificacaoId;
	
	@Column(name = "nome", nullable = false, length = 30)
	private String nome;
	
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "classificacaoBiblioteca", targetEntity = Biblioteca.class)
	private Set<Biblioteca> bibliotecas;

	public Long getClassificacaoId() {
		return classificacaoId;
	}

	public void setClassificacaoId(Long classificacaoId) {
		this.classificacaoId = classificacaoId;
	}

	public String getNome() {
		return nome;
	}

	public void setNome(String nome) {
		this.nome = nome;
	}

}
```


## Classe Emprestimo: ##

```java
import java.io.Serializable;
import java.util.Date;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

@Entity
@Table(name = "emprestimo")
public class Emprestimo implements Serializable {

	private static final long serialVersionUID = 1L;

	@Id
	@Column(name = "emprestimoid")
	@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "emprestimo_emprestimoid_seq")
	@SequenceGenerator(name = "emprestimo_emprestimoid_seq", sequenceName = "emprestimo_emprestimoid_seq", allocationSize = 1)
	private Long emprestimoId;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "bibliotecaid")
	private Biblioteca biblioteca;

	@Column(name = "data_emprestimo", nullable = false)
	@Temporal ( TemporalType . DATE )
	private Date dataEmprestimo;

	@Column(name = "data_encerramento", nullable = false)
	@Temporal ( TemporalType . DATE )
	private Date dataEncerramento;

	@Column(name = "destinatario", nullable = false, length = 100)
	private String destinatario;

	@Column(name = "observacao", length = 200)
	private String observacao;

	@Column(name = "ativo", nullable = false)
	private Boolean ativo;

	public Long getEmprestimoId() {
		return emprestimoId;
	}

	public void setEmprestimoId(Long emprestimoId) {
		this.emprestimoId = emprestimoId;
	}

	public Biblioteca getBiblioteca() {
		return biblioteca;
	}

	public void setBiblioteca(Biblioteca biblioteca) {
		this.biblioteca = biblioteca;
	}

	public Date getDataEmprestimo() {
		return dataEmprestimo;
	}

	public void setDataEmprestimo(Date dataEmprestimo) {
		this.dataEmprestimo = dataEmprestimo;
	}

	public Date getDataEncerramento() {
		return dataEncerramento;
	}

	public void setDataEncerramento(Date dataEncerramento) {
		this.dataEncerramento = dataEncerramento;
	}

	public String getDestinatario() {
		return destinatario;
	}

	public void setDestinatario(String destinatario) {
		this.destinatario = destinatario;
	}

	public String getObservacao() {
		return observacao;
	}

	public void setObservacao(String observacao) {
		this.observacao = observacao;
	}

	public Boolean getAtivo() {
		return ativo;
	}

	public void setAtivo(Boolean ativo) {
		this.ativo = ativo;
	}
}
```


## Classe TipoBiblioteca: ##

```java
import java.io.Serializable;
import java.util.Set;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.OneToMany;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;

@Entity
@Table(name = "tipo_biblioteca")
public class TipoBiblioteca implements Serializable {

	private static final long serialVersionUID = 1L;

	@Id
	@Column(name = "tipoid")
	@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "tipo_biblioteca_tipoid_seq")
	@SequenceGenerator(name = "tipo_biblioteca_tipoid_seq", sequenceName = "tipo_biblioteca_tipoid_seq", allocationSize = 1)
	private Long tipoId;

	@Column(name = "nome", nullable = false, length = 30)
	private String nome;
	
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "tipoBiblioteca", targetEntity = Biblioteca.class)
	private Set<Biblioteca> bibliotecas;

	public Long getTipoId() {
		return tipoId;
	}

	public void setTipoId(Long tipoId) {
		this.tipoId = tipoId;
	}

	public String getNome() {
		return nome;
	}

	public void setNome(String nome) {
		this.nome = nome;
	}
	
}
```


## Classe Usuario: ##

```java
package tk.mylibraries.entities;

import java.io.Serializable;
import java.util.Set;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.OneToMany;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;

@Entity
@Table(name = "usuario")
public class Usuario implements Serializable {

	private static final long serialVersionUID = 1L;

	@Id
	@Column(name = "usuarioid")
	@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "usuario_usuarioid_seq")
	@SequenceGenerator(name = "usuario_usuarioid_seq", sequenceName = "usuario_usuarioid_seq", allocationSize = 1)
	private Long usuarioId;

	@Column(name = "nome", nullable = false, length = 100)
	private String nome;

	@Column(name = "senha", nullable = false, length = 30)
	private String senha;

	@Column(name = "email", nullable = false, length = 100)
	private String email;

	@OneToMany(fetch = FetchType.LAZY, mappedBy = "usuario", targetEntity = Biblioteca.class)
	private Set<Biblioteca> bibliotecas;

	public Long getUsuarioId() {
		return usuarioId;
	}

	public void setUsuarioId(Long usuarioid) {
		this.usuarioId = usuarioid;
	}

	public String getNome() {
		return nome;
	}

	public void setNome(String nome) {
		this.nome = nome;
	}

	public String getSenha() {
		return senha;
	}

	public void setSenha(String senha) {
		this.senha = senha;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}

}
```
