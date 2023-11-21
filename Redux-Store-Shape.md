```js
store = {
  session: { user: null },
  groups: {
    [groupId]: {
      id: number,
      organizerId: number,
      name: string,
      about: string,
      type: string | boolean,
      private: boolean,
      city: string,
      state: string,
      createdAt: string,
      updatedAt: string,
      numMembers: number,
      GroupImages: [
        {
          id: number,
          url: string,
          preview: boolean,
        },
        {
          id: number,
          url: string,
          preview: boolean,
        },
      ],
      Organizer: {
        id: number,
        firstName: string,
        lastName: string,
      },
      Venues: [
        {
          id: number,
          groupId: number,
          address: string,
          city: string,
          state: string,
          lat: float,
          lng: float,
        },
      ],
      // It would make sense to add a `Members` key here for when you get that data
      Members: [
        {
          id: number,
          firstName: string,
          lastName: string,
          Membership: {
            status: string,
          },
        },
        {
          id: number,
          firstName: string,
          lastName: string,
          Membership: {
            status: string,
          },
        },
        {
          id: number,
          firstName: string,
          lastName: string,
          Membership: {
            status: string,
          },
        },
      ],
    },
  },
  events: {
    [eventId]: {
      id: number,
      groupId: number,
      venueId: number,
      name: string,
      description: string,
      type: string,
      capacity: number,
      price: float,
      startDate: string,
      endDate: string,
      numAttending: number,
      Group: {
        id: number,
        name: string,
        private: boolean,
        city: string,
        state: string,
      },
      Venue: {
        id: number,
        address: string,
        city: string,
        state: string,
        lat: float,
        lng: float,
      },
      EventImages: [
        {
          id: number,
          url: string,
          preview: boolean,
        },
        {
          id: number,
          url: string,
          preview: boolean,
        },
      ],
      // It would make sense to add `Attendees` key here for when you get that data.
      Attendees: [
        {
          id: number,
          firstName: string,
          lastName: string,
          Attendance: {
            status: string,
          },
        },
        {
          id: number,
          firstName: string,
          lastName: string,
          Attendance: {
            status: string,
          },
        },
        {
          id: number,
          firstName: string,
          lastName: string,
          Attendance: {
            status: string,
          },
        },
      ],
    },
  },
};
```