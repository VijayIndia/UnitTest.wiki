1.Don't Set AutoWire annotation property directly to the Property<br><br>

Ex:<br>
@AutoWire<br>
private NotificationService notificationService;//No way to mock this object,as its private<br>

