# Active Directory Tasks - Creating OUs, Users, Groups and GPO's

[← Previous: Active Directory Configuration and Installation](01-active-directory-configuration-and-installation.md) · [Back to main README](../README.md)

---

Here we will create OU's Users and learn how does these work in Active Directory.

## 1. Lets create Organizational Units first (OUs)

OUs helps us organize users, groups, and computers into logical containers. We will start by creating 2 OUs: one for IT Support and one for HR

We need to go to Server Manager and click tools and click Active Directory Users and Computers

![Server Manager Tools menu](../images/images_ad_basic_tasks/active_directory_users_and_computers.png)

After going into the active directory users and computers section expland our domain menu (corp.local) and right click it and then select new and then organizational unit

![New Organizational Unit](../images/images_ad_basic_tasks/creating_ous.png)

We are naming the Organizational unit as Departments and we leave the Protect container from accidental deletion checked.

![Departments OU](../images/images_ad_basic_tasks/department_ou.png)

Now we are crating a new organizational unit under the OU `Departments`

![New OU under Departments](../images/images_ad_basic_tasks/new_ou_under_department.png)

Now under this OU - Departments we are creating two sub OUs in our case it is `HR` and `ITSupport`

![HR OU](../images/images_ad_basic_tasks/hr_ou_under_department.png)

![ITSupport OU](../images/images_ad_basic_tasks/itsupport_ou_under_department.png)

## 2. Creating User Accounts

Similar to the one we created OUs we will create Users in both departments

![New User menu](../images/images_ad_basic_tasks/creating_users.png)

Ok we are creating one person with:

- First name: `Johnny`
- Last name: `Bravo`
- User logon name: `jbravo`

![New user Johnny Bravo](../images/images_ad_basic_tasks/TODO_config_user_jbravo_FULL_NAME.png)

We are creating a weak temporary password so that the user will change their password on their next logon

![User must change password at next logon](../images/images_ad_basic_tasks/created_jbravo_user.png)

and the password should be strong enough

![Johnny Bravo created in HR](../images/images_ad_basic_tasks/jbravo_user_under_hr_ou.png)

We do the same for ITSupport OU now:

Name details for IT Support:

- First name: Mary
- Last name: Jane
- User logon name: mjane

and then click next

![Mary Jane created in ITSupport](../images/images_ad_basic_tasks/created_user_mjane_under_itsupport.png)

## 3. Creating Security Groups

In Windows Active Directory Groups are used to manage permissions or apply policies to multiple users at once

Now in the active directory users and computers we right click HR -> New -> Group

And the details we are giving are:

- Group name: `Managers`
- Grpup scope: `Global`
- Group Type: `security`

![Managers group](../images/images_ad_basic_tasks/managers_security_group_hr.png)

We are gonna repeat the same for ITSupport Department OU:

Group Details:

- Group name: `HelpDesk`
- Group scope: `Global`
- Group type: `security`

![HelpDesk group](../images/images_ad_basic_tasks/help_desk_security_group_itsupport.png)

Yep now we have created two security groups named Managers under HR and HelpDesk under ITSupport

![Managers group under HR](../images/images_ad_basic_tasks/security_group_hr.png)

![HelpDesk group under ITSupport](../images/images_ad_basic_tasks/security_group_itsupport.png)

## 4. Adding Users to the Groups

Lets assign our users to their respective department groups

In active Directory Users and Computers double click johnny bravo and go the members of tab and then click add...

![Member Of tab](../images/images_ad_basic_tasks/adding_users_hr.png)

Type `managers` and click check names and then click Ok.

Click apply and then click Ok

We are gonna do the same for Mary Jane in the ITSupport and join mjane into HelpDesk

![Adding mjane to HelpDesk](../images/images_ad_basic_tasks/adding_users_itsupport.png)

Now we added two users to their respective security groups jbravo (Johnny Bravo) as manager in HR Department OU and mjane (Mary Jane) as HelpDesk in ITSupport Department OU.

## 5. Moving CLIENT01 into Appropriate OU

To make sure the GPOs (Group Policy Objects) gets applied correctly we need to move our client machine (CLIENT01) into the OU we're working with.

The steps we will be flowing:

1. In Active Directory Users and Computers, expanding our domain (corp.local) and clicking on computers.
2. Then we select and right-click the CLIENT01 and click move

![Move CLIENT01](../images/images_ad_basic_tasks/moving_client01_to_hr_ou.png)

We are selecting HR Department here

![Select HR Department](../images/images_ad_basic_tasks/hr_ou_selected_for_moving_client01.png)

*NOTE: GPOs targeting computers will onlly work if the computers are in the right OU.*

## 6. Creating Linking and Pushing a GPO

We will now create a Group Policy Object (GPO) that displays a message when users log in. This will help confirm the GPO is working.

We can do this by going to Server Manager - tools and Group Policy Management.

![Group Policy Management](../images/images_ad_basic_tasks/tools_group_policy_management.png)

We can now expand forest: corp.local and expand domains and then right clicking HR and then `Create a GPO in this domain, and Link it here`

![Create a GPO and link it](../images/images_ad_basic_tasks/creating_gpo.png)

We are naming that HR Login Message:

![New GPO name](../images/images_ad_basic_tasks/defining_new_gpo.png)

Now we right click the new GPO under HR and click edit and new tab opens

Now we can navigate to Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options and there we can select and click `Interactive logon: Message title for users attempting to log on.`

![Security Options in GPO editor](../images/images_ad_basic_tasks/option_to_choose_gpo.png)

Now we click define this policy and then write `HR Notice` and then click apply and OK

Similarly we do for the `interactive logon: message text for users attempting to log on`

and then click define this policy setting in the template and type the message 'This system is for HR use only' and we click OK

![Message text policy](../images/images_ad_basic_tasks/interactive_logon_text.png)

In the left panel of the group policy management right click HR and click Group Policy Update, This will push the GPO update remotely to all computers in that OU - including our CLIENT01

![Force Group Policy update](../images/images_ad_basic_tasks/pushing_gpo_update.png)

![Remote Group Policy update results](../images/images_ad_basic_tasks/gpo_update_result.png)

## 7. Testing the GPO

Now lets test that if the login message works.

- Powering on `CLIENT01`, or restarting if it's already running.
- We should see the login message that we kept!

![CLIENT01 restarting](../images/images_ad_basic_tasks/restarting_page.png)

After we click ctrl, alt dlt this pops up

![HR Notice login message](../images/images_ad_basic_tasks/hr_notice_popup.png)

---

[← Previous: Active Directory Configuration and Installation](01-active-directory-configuration-and-installation.md) · [Back to main README](../README.md)
