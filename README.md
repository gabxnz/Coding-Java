package aula2;

public class Principal {
	
	public static void main(String[] args) {
		
		Carro Nivus = new Carro();
		Nivus.setMarca("VW");
		Nivus.setAno(2025);
		Nivus.setModelo("Nivus Hatch");
		Nivus.setCor("Cinza");
		
		System.out.println(Nivus.getModelo() + " - " + Nivus.getCor());
		
		Carro Palio = new Carro();
		Palio.setMarca("Fiat");
		Palio.setAno(2015);
		Palio.setModelo("Palio fire");
		Palio.setCor("Branco");
	
		System.out.println(Palio.getModelo() + " - " + Palio.getCor());
	
		Carro Sandero = new Carro();
		Sandero.setMarca("Renault");
		Sandero.setAno(2019);
		Sandero.setModelo("Sandero Stepway");
		Sandero.setCor("Preto");
	
		System.out.println(Sandero.getModelo() + " - " + Sandero.getCor());
	
	}
}






package aula2;

public class Carro {
	
	private String marca;
	
	public String getMarca() {
		return this.marca;
	}
	
	public void setMarca(String marca) {
		this.marca = marca;
	}
	
	
	private int ano;
	
	public int getAno() {
		return this.ano;
	}
	
	public void setAno(int ano) {
		this.ano = ano;
	}
	
	private String cor;
	
	public String getCor() {
		return this.cor;
}

	public void setCor(String cor) {
		this.cor = cor;
	}
	
	private String modelo;
	
	public String getModelo() {
		return this.modelo.toUpperCase();
}

	public void setModelo(String modelo) {
		this.modelo = modelo;
	}
}
