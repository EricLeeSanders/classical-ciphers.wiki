# Design

### Model View Presenter 
I used a Model View Presenter design pattern for interaction between the view and the ciphers. The view sends user input interactions to the presenter, and the presenter decides what to do with the input. It can change the view and/or run a cipher. The view is comprised of various JPanels that can all interact directly with the CipherPresenter. The panels are contained within the CipherView. The CipherView realizes the ICipherView interface. The CipherPresenter communicates through the ICipherView. This abstraction allows for easier testing and more flexibility with changing views.

For example, the user clicks the Encrypt button which is on the MainPanel. The MainPanel informs the CipherPresenter that the Encrypt Button was clicked. The CipherPresenter then determines what type of cipher the user wants to perform and wether it is an encryption, decryption, or auto decryption. The CipherPresenter then asks the CipherView for the values that it needs. The CipherView then gets the values from the panels and returns it to the CipherPresenter. The CipherPresenter runs the cipher and then tells the CipherView to update itself with the information that is passed as a parameter.

### Observer Pattern
I also make use of the Observer Pattern. This is mostly done for logging. I didn't want the Business Models (ciphers) to know the existence of the views. Therefore, I added a layer of abstraction by creating the ICipherObserver interface and implementing the Observer Pattern. As the ciphers are working, the notify the observes of new information. For instance, when the Shift Cipher begins to encrypt it sends to its observers a message with the text "Doing a shift encryption..."

In the case of my program, there is only one observer and that observer is the CipherPresenter. The Cipher Presenter receives the message from the cipher and informs the CipherView. The CipherView gets the message and displays it as a log. Therefore, the model doesn't know the view or the presenter, which is what we need.
ICipherPresenter Iterface
````Java
public interface ICipherObserver {
	public void notifyMessage(String message);
}
````
CipherPresenter attaches itself to the ShiftCipher
````Java
shiftCipher.attachObserver(this);
````
Shift Cipher attaches an ICipherObserver and stores it in a list (which should probably be a CopyOnWriteArrayList)
````Java
private List<ICipherObserver> cipherObservers = new ArrayList<ICipherObserver>();
````
````Java
public void attachObserver(ICipherObserver cipherObserver) {
	cipherObservers.add(cipherObserver);
}
````


Shift Cipher notifies observers at the beginning of the encryption
````Java
notifyObserversMessage("Doing a shift encryption...");
````
````Java
private void notifyObserversMessage(String message) {
	for (ICipherObserver cipherObserver : cipherObservers) {
		cipherObserver.notifyMessage(message);
	}
}
````
CipherPresenter receives the message and tells the view to update it's log
````Java
@Override
public void notifyMessage(String message) {
	view.updateLog(message);

}
````

### Class Diagram
![Class Diagram](http://i.imgur.com/Zl51rXl.png)