

                                           ***Programación Del Juego***

1)Bueno lo primero es que se crea un nuevo proyecto se lo coloca el nombre y luego las clases que son:
*principal
*cancha
*Raqueta
*pelota

como se ve a continuacion

		package com.devdav4women.juegotenis;
		
		import javax.swing.JFrame;
		
		public class Principal {






		
			public static void main(String[] args) throws InterruptedException {
				// TODO Auto-generated method stub
				Cancha cancha = new Cancha();
				JFrame miVentana = new JFrame("Juego Tenis");
				miVentana.add(cancha);
				
				miVentana.setSize(300, 300);
				miVentana.setVisible(true);
				miVentana.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
				
				while (true) {
					cancha.mover();
					cancha.repaint();
					Thread.sleep(10);
				}
		
			}
		
		}



		package com.devdav4women.juegotenis;
		
		import java.awt.Graphics;
		import java.awt.Graphics2D;
		import java.awt.event.KeyEvent;
		import java.awt.event.KeyListener;
		
		import javax.swing.JOptionPane;
		import javax.swing.JPanel;
		
		public class Cancha extends JPanel {
			Pelota pelota = new Pelota(this);
			Raqueta raqueta = new Raqueta(this);
			
			public Cancha() {
				// TODO Auto-generated constructor stub
				addKeyListener(new KeyListener() {
					
					@Override
					public void keyTyped(KeyEvent e) {
						// TODO Auto-generated method stub
						
					}
					
					@Override
					public void keyReleased(KeyEvent e) {
						// TODO Auto-generated method stub
						raqueta.keyReleassed(e);
					}
					
					@Override
					public void keyPressed(KeyEvent e) {
						// TODO Auto-generated method stub
						raqueta.keyPressed(e);
				}
				});
		
				setFocusable(true);
			}
		
			@Override
			public void paint(Graphics g) {
				// TODO Auto-generated method stub
				super.paint(g);
				Graphics2D graphics2d = (Graphics2D) g;
				pelota.pintarPelota(graphics2d);
				raqueta.pintarRaqueta(graphics2d);
		
		
			}
		
			public void  mover() {
				pelota.moverPelota();
				raqueta.moverRaqueta();
			}
		
		
	public void  gameOver() {
				JOptionPane.showMessageDialog(this, "Se termino el juego", "Game Over", JOptionPane.YES_NO_OPTION);
				System.exit(ABORT);
		
		


	}
		
		}



public class Pelota {
	
	int x = 5;
	int y = 5;
	
	int xa = 1;
	int ya = 1;
	
	Cancha cancha;
	public Pelota(Cancha cancha) {
		// TODO Auto-generated constructor stub
		this.cancha = cancha;
	}
	
	public void moverPelota() {
		if (x + xa < 0) {
			xa = 1;
		}
		if (x + xa > cancha.getWidth() - 30) {
			xa = -1;

		}
		if (y + ya <0) {
			ya = 1;
		}
		/*if (y + ya > cancha.getHeight() - 30) {
			ya = -1;
		}*/
		if (colision()) {
			ya = -1;
			
		}
		
		if (y + ya > cancha.getHeight() - 30) {
			cancha.gameOver();
		}
		
		x= x + xa;
		y = y + ya;
	}
	
	public void pintarPelota(Graphics2D graphics2d) {
		// 
		graphics2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
		graphics2d.fillOval(x, y, 30, 30);
		

	}
	
	public Rectangle obtenerLimites() {
		return new Rectangle(x, y, 30, 30);
		
	}
	
	public boolean colision() {
		return cancha.raqueta.obtenerLimites().intersects(obtenerLimites());
	}

}

	
2) Se se coloca el código en cada una de las clases y si tiene errores se corrige.
3) Se corre el programa principal.
4) Ala de la pelota se le da un poco mas de velocidad y aumenta su velocidad en donde se encuentras las variables X y Y.
5) Y por ultimo se le cambia lo que es el color.
6)se corre y se le guardan los cambios.
y de esta manera es lo que es programación en java y se realiza en NetBeans.









 

