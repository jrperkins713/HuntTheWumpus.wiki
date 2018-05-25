Welcome to the HuntTheWumpus wiki!
this is the code because I can't figure out how to make a pull request...
### MAIN CLASS!!!
import java.awt.*;
import java.util.Scanner;
import java.util.Random;

## public class HuntTheWumpus{
	public static void main(String[] args){
		int code = 0, lastCode = 0;
		int[] playerPos = randPos();
		int[] lastPos = new int[2];
		int[] wumPos=randPos(), batPos=randPos(), pitPos=randPos(), arrPos=randPos(), temp = new int[2];
		Scanner vReader = new Scanner(System.in);
		Grid grid = new Grid();
		grid.setColor(playerPos[1],playerPos[0],Color.red);
		while(true){
			lastPos[0] = playerPos[0];
			lastPos[1] = playerPos[1];
			while(lastCode == code){

				code = grid.getCode();
				//program was going to fast. This is some slow down code
				int durp;
					for(int i=0;i<1000;i++)
				durp = 1;

			}
			System.out.println("Start");
			lastCode = code;
			switch(code){
				case 87:
					if(playerPos[0]!=0)
						playerPos[0]--;
					break;
				case 65:
					if(playerPos[1]!=0)
						playerPos[1]--;
					break;
				case 83:
					if(playerPos[0]!=4)
						playerPos[0]++;
					break;
				case 68:
					if(playerPos[1]!=4)
						playerPos[1]++;
					break;
			}
			//program was going to fast. This is some slow down code
			int durp;
			for(int i=0;i<1000;i++)
				durp = 1;



			if(lastPos[0]!=playerPos[0]||lastPos[1]!=playerPos[1]){
				System.out.println("Moved to ("+(1+playerPos[1])+", "+(5-playerPos[0])+")");
				grid.setColor(playerPos[0],playerPos[1],Color.red);
				grid.setColor(lastPos[0],lastPos[1],Color.pink);
			}
			for(int i=-1;i<2;i++){
				for(int j=-1;j<2;j++){
					temp[0]=playerPos[0]+i;
					temp[1]=playerPos[1]+j;
					System.out.println("Pass");
					if(samePos(temp,wumPos))
						System.out.println("You smell a wumpus");
				}
			}



		}



	}
	public static boolean samePos(int[] play, int[] thing){
		if(play[0] ==thing[0]&&play[1]==thing[1])
			return true;
		else return false;
	}

	public static int[] randPos(){
		Random rand = new Random();
		int[] temp = {rand.nextInt(5),rand.nextInt(5)};
		return temp;
	}

}

### INTERFACE CLASS!!!

import javax.swing.*;
import java.awt.*;
import java.awt.Dimension;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

## public class Grid{
	private JPanel[][] grid;
	private JFrame theGUI;
	private Container pane;
	private int durp;

	public Grid(){
		grid = new JPanel[5][5];
		theGUI = new JFrame();
		theGUI.setSize(500,500);
		pane = theGUI.getContentPane();

		pane.setLayout(new GridLayout(5,5));
		for(int i=0;i<grid.length;i++){
			for(int j=0;j<grid[i].length;j++){
				grid[j][i] = new JPanel();
				grid[j][i].setBackground(Color.white);
				grid[j][i].setBorder(BorderFactory.createLineBorder(Color.black));
				pane.add(grid[j][i]);
			}
		}
		theGUI.setVisible(true);
		theGUI.setFocusable(true);
		theGUI.requestFocusInWindow();

		theGUI.addKeyListener(new KeyListener(){
			@Override
		    public void keyTyped(KeyEvent e) {}

		    @Override
		    public void keyReleased(KeyEvent e) {}

		    @Override
		    public void keyPressed(KeyEvent e) {
		    	durp = e.getKeyCode();

		    }
            });

	}

	public void setColor(int x, int y, Color c){
		grid[y][x].setBackground(c);
	}


	public int getCode(){
		int code = durp;
		durp = 0;
		return code;
	}
}