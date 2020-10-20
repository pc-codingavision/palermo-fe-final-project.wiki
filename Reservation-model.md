# Reservation model

## codice TypeScript per l'interfaccia della prenotazione: 

export interface **Reservation** {
  * **id**: ID numerico della prenotazione.
  * **tenant_name**: Nome del tenant.
  * **tenant_surname**: Cognome del tenant.
  * **tenant_email**: E-mail del tenant.
  * **tenant_phone**: Numero cellulare del tenant.
  * **guest_number**: Numero di ospiti all'interno della guest house.
  * **check_in**: Data in cui è previsto il check-in alla guest house.
  * **check_out**: Data in cui è previsto il check-out dalla guest house.
  * **special_request**: Richiesta speciale per l'host.
}
