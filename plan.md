# Project Plan: TerraCloud

**Description:** A simple, user-friendly web hosting platform built with Ruby on Rails, allowing users to manage their domains and hosting plans.


## Development Goals

- [ ] Configure the tailwindcss-rails gem by running the install commands provided by the gem. Set up basic styling in application.tailwind.css, including a basic theme and typography.
- [ ] Add model validations for the Domain model to ensure name, plan, and status are present and that the domain name is unique for each user.
- [ ] Customize the domains scaffold views (index.html.erb, show.html.erb, new.html.erb, edit.html.erb) to use Tailwind CSS classes for a modern and responsive UI, including improved table styling, form elements, and button designs.
- [ ] Implement logic in the Domains controller to associate domains with the current logged-in user (current_user). This includes modifying the create and update actions to set the user_id.
- [ ] Add authorization to the Domains controller using `before_action :authenticate_user!` and `before_action :correct_user, only: [:show, :edit, :update, :destroy]` to ensure users can only manage their own domains.
- [ ] Implement the `correct_user` method to check if the current user owns the domain they are trying to access or modify.
- [ ] Update the Domain model to establish a `belongs_to :user` association.
- [ ] Update the User model to establish a `has_many :domains` association.
- [ ] Modify the domains index view to only show domains belonging to the currently logged-in user using `current_user.domains`.
- [ ] Add a flash message to the domains controller to provide feedback to the user after creating, updating, or deleting a domain.
- [ ] Implement a basic hosting plan selection system. Add a dropdown menu to the domain creation form to select a hosting plan (e.g., Basic, Standard, Premium). Store this selection in the `plan` attribute of the Domain model. You can hardcode available plans or potentially store them in a database table later.
- [ ] Add a status attribute to the Domain model (e.g., Active, Inactive, Suspended) and provide a way to change the status of a domain in the admin panel (if you decide to create an admin role).
