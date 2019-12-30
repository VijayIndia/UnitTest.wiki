1.Don't Set AutoWire annotation property directly to the Property

Ex:
@AutoWire
private NotificationService notificationService;//No way to mock this object,as its private

