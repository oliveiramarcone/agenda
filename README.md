import sqlite3
import tkinter as tk
from tkinter import messagebox

# Função para conectar ao banco de dados (ou criar um novo)
def conectar_bd():
    conn = sqlite3.connect('agenda_tarefas.db')  # Cria o banco de dados ou conecta se já existir
    return conn

# Função para criar a tabela de tarefas
def criar_tabela():
    conn = conectar_bd()
    cursor = conn.cursor()
    
    # Comando SQL para criar a tabela 'tarefas'
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS tarefas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nome TEXT NOT NULL,
        descricao TEXT,
        data_inicio TEXT NOT NULL,
        data_fim TEXT NOT NULL,
        tipo_tarefa TEXT NOT NULL,
        situacao TEXT CHECK(situacao IN ('feito', 'não feito')) NOT NULL
    )
    ''')
    
    # Salva as alterações no banco de dados
    conn.commit()
    
    # Fecha a conexão
    conn.close()

# Função para inserir uma tarefa
def inserir_tarefa():
    nome = entry_nome.get()
    descricao = entry_descricao.get()
    data_inicio = entry_data_inicio.get()
    data_fim = entry_data_fim.get()
    tipo_tarefa = entry_tipo_tarefa.get()
    situacao = var_situacao.get()

    if not nome or not descricao or not data_inicio or not data_fim or not tipo_tarefa or not situacao:
        messagebox.showerror("Erro", "Todos os campos são obrigatórios")
        return

    conn = conectar_bd()
    cursor = conn.cursor()

    cursor.execute('''
    INSERT INTO tarefas (nome, descricao, data_inicio, data_fim, tipo_tarefa, situacao)
    VALUES (?, ?, ?, ?, ?, ?)
    ''', (nome, descricao, data_inicio, data_fim, tipo_tarefa, situacao))

    conn.commit()
    conn.close()
    
    messagebox.showinfo("Sucesso", f"Tarefa '{nome}' inserida com sucesso!")
    listar_tarefas()  # Atualiza a lista de tarefas após inserção

# Função para listar todas as tarefas
def listar_tarefas():
    for row in treeview.get_children():
        treeview.delete(row)
    
    conn = conectar_bd()
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM tarefas')
    tarefas = cursor.fetchall()
    
    for tarefa in tarefas:
        treeview.insert("", "end", values=(tarefa[0], tarefa[1], tarefa[2], tarefa[3], tarefa[4], tarefa[5], tarefa[6]))
    
    conn.close()

# Configuração da interface gráfica com Tkinter
root = tk.Tk()
root.title("Gestão de Tarefas")
root.geometry("700x500")

# Criação dos campos de entrada de dados
label_nome = tk.Label(root, text="Nome da Tarefa:")
label_nome.grid(row=0, column=0, padx=10, pady=10)

entry_nome = tk.Entry(root, width=40)
entry_nome.grid(row=0, column=1, padx=10, pady=10)

label_descricao = tk.Label(root, text="Descrição da Tarefa:")
label_descricao.grid(row=1, column=0, padx=10, pady=10)

entry_descricao = tk.Entry(root, width=40)
entry_descricao.grid(row=1, column=1, padx=10, pady=10)

label_data_inicio = tk.Label(root, text="Data de Início (AAAA-MM-DD):")
label_data_inicio.grid(row=2, column=0, padx=10, pady=10)

entry_data_inicio = tk.Entry(root, width=40)
entry_data_inicio.grid(row=2, column=1, padx=10, pady=10)

label_data_fim = tk.Label(root, text="Data de Fim (AAAA-MM-DD):")
label_data_fim.grid(row=3, column=0, padx=10, pady=10)

entry_data_fim = tk.Entry(root, width=40)
entry_data_fim.grid(row=3, column=1, padx=10, pady=10)

label_tipo_tarefa = tk.Label(root, text="Tipo da Tarefa:")
label_tipo_tarefa.grid(row=4, column=0, padx=10, pady=10)

entry_tipo_tarefa = tk.Entry(root, width=40)
entry_tipo_tarefa.grid(row=4, column=1, padx=10, pady=10)

label_situacao = tk.Label(root, text="Situação:")
label_situacao.grid(row=5, column=0, padx=10, pady=10)

var_situacao = tk.StringVar(value="não feito")
radio_nao_feito = tk.Radiobutton(root, text="Não Feito", variable=var_situacao, value="não feito")
radio_nao_feito.grid(row=5, column=1, padx=10, pady=10)

radio_feito = tk.Radiobutton(root, text="Feito", variable=var_situacao, value="feito")
radio_feito.grid(row=5, column=2, padx=10, pady=10)

# Botão para inserir tarefa
botao_inserir = tk.Button(root, text="Inserir Tarefa", command=inserir_tarefa)
botao_inserir.grid(row=6, column=1, pady=20)

# Treeview para listar as tarefas
treeview = tk.Treeview(root, columns=("ID", "Nome", "Descrição", "Data Início", "Data Fim", "Tipo", "Situação"), show="headings")
treeview.grid(row=7, column=0, columnspan=3, padx=10, pady=10)

# Definir as colunas do Treeview
treeview.heading("ID", text="ID")
treeview.heading("Nome", text="Nome")
treeview.heading("Descrição", text="Descrição")
treeview.heading("Data Início", text="Data Início")
treeview.heading("Data Fim", text="Data Fim")
treeview.heading("Tipo", text="Tipo")
treeview.heading("Situação", text="Situação")

# Chamar a função para criar a tabela
criar_tabela()

# Listar as tarefas inicialmente
listar_tarefas()

# Rodar a interface gráfica
root.mainloop()
