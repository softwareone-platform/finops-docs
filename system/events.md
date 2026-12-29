# Events

The **Events** page is a read-only page that allows you to view all events that have occurred within your organization.&#x20;

The data on this page is continuously updated, so you can monitor and track events in real time. You can view both system-generated and user-generated events. The following are examples of events:

* Discovery of new resources for cloud accounts.
* Automatic assignment of resources to a pool.
* Invitations sent to new account members.
* Resource discovery failures.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/ffc_events_page.png" alt=""><figcaption><p>Events page in FinOps for Cloud.</p></figcaption></figure></div>

In addition to viewing a list of events, you can also search for a specific event, filter the events based on severity, and select an event to view detailed event information.

### Filtering events

By default, all events are displayed on the page.&#x20;

To filter the list of events, choose from one of these options: **Info**, **Warning**, or **Error**.&#x20;

Additionally, you can also use the date selector <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAYAAADimHc4AAAD5UlEQVR4AeydsW4TQRRFPfwDBFHYruETQEg0SGmgS0H4gyjwLbjIF5CGVDRBdDR0NJSUawkpiG9Ay33yriJH3lnPvLFvsnvRPO96Z+689+7xoCiJlHsT/aM6IABU+ycTARAAsgPk9DoBAkB2gJxeJ0AAyA6Q0+/8BMxms3oWCXL/k1htNrfr+nYOYNcN3PX9xwngFlETADIMARAAsgPk9DoBAkB2gJzefQLwtfIhYjGfz7/ieoVY+7q/r7+b6/f9PqO+q6bXBWo97NP3zbsAoICPSHCJOK3r+iWuB4ihj4Om11M0etl4gNu8kQ0AiWukPEaMfRw3XmT5kAVgOp2+y8o2YFGuJ8kAkOhpCOHDgL3Mai3AE/MmVZwMAInepCZZrR/+a443yQBg42OExmYHkr3JAfBkc249hQPJ3uQAuI9EnaOqqlANODobX01EvVktWX/NAbC+g965HBAAl31+sQD4PXTtIAAu+/xiAfB76NpBAFz2+cUC4PcwukPfZHEA9p3BIUefoanzxQGkFjD29QJA/gQIgACQHSCn1wkQALID5PQ6AUMDMOSfBVhvpXnpBJR2NHG/YQJINIG5XACY7iO3AMAE5hAApvvILQAwgTkEgOk+ctMATKfTz/i5wW8Lu0ctScM0prWw+yQxFpvGtBZ2j0eUQQGApusQwit0/MjC7u0Z7rcattY0WEzRI2+xsXcAMO9TV/WxuVYTWxObK6Vv9yl13TsAFP4c0TVic60mtiY2V0rf7lPkygDwL1J5bK6VxdbE5krp232KXAsC2K6euq5/dK2MzbWa2JrYXCl9u0+p694BLJfL113Fx+ZaTWxNbK6Uvt2n1HXvAKzw5tu6F7j/08RF8wxv+0ezlqbvr3D7FRQAVh5MPEI8bOLInqUEdFR9Sq2xtTQAsaLGNCcAZNoCIABkB8jpdQIEgOwAOb1OgBOAVy4AXgedegFwGuiVC4DXQadeAJwGeuUC4HXQqRcAp4FeuQB4HXTqBcBpoFcuAF4HnXoBcBrold9NAN6ub5FeAMgwBEAAyA6Q0+sECADZAXL6nBNgv0zVWfYs8jfDhjDX2fhqIurNasn6azKAEMLP9S30rnUgZHiTDKCu619tQl3XHcjxJhkAUn5BaGx2INmbZABVVVmS8835R/30vPEmyYQEANf7ItHb63e6MwdyPckC0CQM+D/vvd2POcwDmB9yPcgGYAmXy+UCBTzD/RniG+IvYujDerRez6x388DTsAuAJUYB3/EJOEG8QDxADPrvB6A/69F6PbHezQNPuAF4kks7mQgA+VMgAAJAdoCcXidAAMgOkNPrBPQA2PX0fwAAAP//sASD/wAAAAZJREFUAwCxqpbup+p4xAAAAABJRU5ErkJggg==" alt="<svg xmlns=&#x22;http://www.w3.org/2000/svg&#x22; height=&#x22;24px&#x22; viewBox=&#x22;0 -960 960 960&#x22; width=&#x22;24px&#x22; fill=&#x22;#1f1f1f&#x22;><path d=&#x22;M320-400q-17 0-28.5-11.5T280-440q0-17 11.5-28.5T320-480q17 0 28.5 11.5T360-440q0 17-11.5 28.5T320-400Zm160 0q-17 0-28.5-11.5T440-440q0-17 11.5-28.5T480-480q17 0 28.5 11.5T520-440q0 17-11.5 28.5T480-400Zm160 0q-17 0-28.5-11.5T600-440q0-17 11.5-28.5T640-480q17 0 28.5 11.5T680-440q0 17-11.5 28.5T640-400ZM200-80q-33 0-56.5-23.5T120-160v-560q0-33 23.5-56.5T200-800h40v-80h80v80h320v-80h80v80h40q33 0 56.5 23.5T840-720v560q0 33-23.5 56.5T760-80H200Zm0-80h560v-400H200v400Zm0-480h560v-80H200v80Zm0 0v-80 80Z&#x22;/></svg>" data-size="line"> to choose a custom date range for the events you want to view.&#x20;

### Searching for an event

To search for a specific event, enter a keyword in the **Search** field and press **Enter**.

### Viewing event details

To view detailed information for an event, select the event.&#x20;

You can then view the date and time the event occurred, a description of the event, and details of the object involved in the event.
