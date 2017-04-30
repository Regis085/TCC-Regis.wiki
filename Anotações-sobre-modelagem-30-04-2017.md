Conta {
	id;
	nome;
	saldoInicial;
	idUsuario
	
	public void sacar(BigDecimal valor) {
		checarSaldo(valor);
		saldo -= valor;
	}
	
	private void checarSaldo(valor) {
		...
	}
}

Transacao {
	executar() abstrato;
}

Debito : Transacao {
	conta;
	idUsuario;
	valor;
	
	executar() {
		conta.sacar(valor);
	}
}

Credito : Transacao {
	conta;
	idUsuario;
	valor;
	
	executar() {
		conta.depositar(valor);
	}
}

Transferencia : Transacao {
	contaDestino;
	contaOrigem;
	idUsuario;
	valor;
	debito;
	credito;
	
	Transferencia(contaDestino, contaOrigem, valor, idUsuario) {
		...
		debito = new Debito(contaOrigem, valor, idUsuario);
		credito = new Debito(contaDestino, valor, idUsuario);
	}
	
	executar() {
		debito.executar();
		credito.executar();
	}
}

Service {
	
	@Transactional
	efetuarTransacao(Transacao t) {
	
		t.executar();
	
		transacaoRepositorio.salvar(t);
		contaRepositorio.salvar(t.getContaDestino());
		contaRepositorio.salvar(t.getContaOrigem());
	}
}


Transacao t = new Transferencia(contaOrigem, contaDestino, valor, idUsuario);


service.efetuarTransacao(t);






