Welcome to the sims-2023-group-8-team-b wiki!

This was done as a student project for SIMS and HCI courses. SIMS defined the backend requirements, and HCI was focused on frontend and UI.
Application models four types of users: Owner, Guest, Guide and Tourist. Owner UI was designed for an unexperienced user on a tablet device.

This document will describe some of the owner features and workflows.

## **Login**
In order to login as an owner use credentials:
* Username: miki
* Password: toki

## **Home screen**
Owners home screen includes display of:
* Reservations (past, present and future)
* Owners accommodations
* Postponement requests for reservations
* Reviews
* Forums

There are also notification and account buttons as well as help feature which was done for HCI course.

<img src="https://github.com/Mihailo44/sims-2023-group-8-team-b/assets/116558482/6cca1d63-f457-43ff-aba0-79fe8b26dd6a" height=390 width=550>

Owner Home Screen

## **Reservations**
### Reservation review

In order to review a guest that was staying at the accommodation you need to double click on that reservation. If leaving a review is possible new view with review form will be displayed, otherwise you will be notified why it is not possible to leave a review via dialogue.

<img src="https://github.com/Mihailo44/sims-2023-group-8-team-b/assets/116558482/ba270551-68b3-4c24-b6da-db9b4d6cfef4" height=390 width=550>

Guest review form

## **Postponement**

Guest can submit a postponement request which will be displayed in Postponement section, it can be approved or declined. If the request is approved the application checks accommodations availability in the new date range if it's available, postponement is successful if it is not owner is notified that the reservation can’t be postponed.

<img src="https://github.com/Mihailo44/sims-2023-group-8-team-b/assets/116558482/d2ed19c7-46b3-4fe6-8083-c7013d21a58e" height=390 width=550>

Postponement dialogue
        

        `public void ApproveCmdExecute()
        {
            Reservation reservation = _reservationService.ReservationRepository.GetById(SelectedRequest.Reservation.Id);
            PostponementRequest request = _postponementRequestService.PostponementRequestRepository.GetById(SelectedRequest.Id);
            bool accommodationAvailability = _reservationService.IsReserved(reservation.Accommodation.Id, SelectedRequest.Start, SelectedRequest.End);

            if (!accommodationAvailability)
            {
                reservation.Start = SelectedRequest.Start;
                reservation.End = SelectedRequest.End;
                _reservationService.ReservationRepository.Update(reservation, reservation.Id);

                request.Status = PostponementRequestStatus.APPROVED;
                _postponementRequestService.PostponementRequestRepository.Update(request, request.Id);
                MessageBox.Show("Reservation has been postponed", "Postponement Dialogue", MessageBoxButton.OK, MessageBoxImage.Information);
            }
            else
            {
                MessageBox.Show("Postponement is not possible", "Postponement Dialogue", MessageBoxButton.OK, MessageBoxImage.Information);
                request.Status = PostponementRequestStatus.DENIED;
                request.Comment = "Sorry, the accommodation is reserved in this timeframe";
                _postponementRequestService.PostponementRequestRepository.Update(request, request.Id);
            }
            Messenger.Reset();
            _window.Close();
        }`

Command that handles the case when user taps APPROVE

## **Accommodations**

Accommodation tab displays owners accommodations and information related to them. Application calculates which locations are popular based on yearly occupancy rates, so if an accommodation is on a popular location a medal will be displayed if it is not a downvote will.




