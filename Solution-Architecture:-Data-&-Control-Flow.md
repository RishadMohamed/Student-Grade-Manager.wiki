**<h1>Solution Architecture: Data & Control Flow</h1>**
**<h2>High-level system organization and Flow of control through the system</h2>**
Initially the user will be directed to the home page which consist of a button which leads to the login page. If the user has an existing account the user can login through registered email and password. once the login button is pressed, if the entered fields are acceptable the user is directed to Student zone. If not user can click the register here link to register himself as a new user. Under the sign up page the user required to enter the full name, valid email address, a password which should have more than six characters. once the register button is pressed, if the entered fields are acceptable the user is directed to Student zone.<br><br>

There are 3 options inside the Student zone page. They are grade calculation button, admin dashboard button and student dashboard button. Any user can click the grade calculation button and do the grade calculation. If the user has not registered as a student, the user cannot enter into the admin dashboard. Once the student dashboard button is clicked, if the user is already registered as a student user will be directed to the student dashboard page or else user will be directed to student add details page.<br><br>

Once the user registered as a student in the student add detail page user will be directed to the student dashboard. In the student dashboard there are 4 options. They are grade button, student detail view button, student add detail button and course delete button. In the student detail view button student can view his/her details. In the delete button student can delete their added courses. When the grade button is selected user will be directed to the grade dashboard.<br><br>

In the grade dashboard there are 4 options. They are rank viewer button, course view button, course add button and grade calculation button. The user can click the grade calculation button and do the grade calculations. Using course add button the user can enter into course add page and add details to the already registered courses by the admin or add details of a new course of his preference. Using the course view button the user can view the details of courses added by the user. Using the rank view button the user can view his/her rank.<br><br>

In the admin dashboard there are 4 options. They are course add button, course view button, course update button and course delete button. In the course add button admin can register new courses. In the course view button admin can view the course details of a corresponding course. In the course update button admin can update existing course details. In the course delete button admin can delete an existing course details.<br><br><br>
![Control flow of the Application](https://github.com/AarahJF/Student-Grade-Manager/blob/master/wiki%20images/page%20flow%20of%20application.jpg)
<br><br>
**<h2>Flow of data through the system and storage of data at various points in the system</h2>**
we have described the flow and the storage of data using the below diagram. Which explains the connection between the application pages and database according to their datas.<br>
![Data flow of the Application](https://github.com/AarahJF/Student-Grade-Manager/blob/master/wiki%20images/flow%20of%20data.drawio%20(1).png)

**<h2>Software construction concepts</h2>**
**<h3>Database Software Constructions</h3>**
<ul>
    <li>Using FireBaseAuth class
        <ul>
            <li>Using signInWithEmailAndPassword() method of FirebaseAuth class</li>
            <li>Using createUserWithEmailAndPassword() method of FirebaseAuth class</li>
            <li>Using getException().getMessage() method of FirebaseAuth class(to display error message when signing in)</li>
            <li>Using getInstance().getCurrentUser() methods of FirebaseAuth class</li>
            <li>Using getInstance().signOut() method of FirebaseAuth class</li>
       </ul>
    </li>
    <li>Using DatabaseReference class
        <ul>
            <li>Using the setValue() method of FirebaseDatabase.getInstance().getReference()</li>
            <li>Using getValue method under DataSnapshot class</li>
            <li>Using addListenerForSingleValueEvent() method under FirebaseDatabase class</li>
            <li>Using setValue(null) method under DatabaseReference class(remove a node)</li>
            <li>Using getKey() method under DataSnapshot class</li>
       </ul>
    </li>
    
</ul>

**<h3>GUI Components</h3>**
<ul>
    <li>Using Button class
        <ul>
             <li>Overriding setOnClickListener method in button class</li>
        </ul>
    </li>
    <li>Using EditText class
        <ul>
            <li>Using getText() method of EditText class(to get user input)</li>
            <li>using setHint() method under EditText class</li>
        </ul>
    </li>
    <li>Using TextView class
        <ul>
            <li>Using setText() method of TextView class(to display text)</li>
        </ul>
    </li>
    <li>Using  ProgressBar class
        <ul>
             <li>Using setVisibility method of progressBar class</li>
        </ul>
    </li>
    <li>Using  ImageButton class
        <ul>
            <li>Overriding setOnClickListener method in button class</li>
       </ul>
    </li>
    <li>Using AutoCompleteTextView class
        <ul>
             <li>Instance of AutoCompleteTextView class(to autocomplete the text)</li>
        </ul>
    </li>
    <li>Using Spinner class
        <ul>
            <li>Spinner class(to display dropdown menu)</li>
            <li>Using setOnItemSelectedListener() method under Spinner class</li>
            <li>Using getSelectedItem() method</li>
        </ul>
    </li>
    <li>Using CheckBox class
        <ul>
           <li>Using isChecked() method</li>
           <li>Using setChecked() method</li>
        </ul>
    </li>

</ul>

**<h3>GUI Construction</h3>**
<ul>
    <li>Java classes extends AppCompatActivity, overriding the onCreate() method </li>
    <li>using the findViewById() method to link the xml components with java class components</li>
    <li>Using AleartDialog class
    <ul>
        <li>AlertDialog() and Builder() methods of AlertDialog </li>
    </ul>
    </li>
    <li>Overriding the onCreateOptionsMenu method(to create a menu)
    <ul>
        <li>Overriding the onOptionsItemSelected method(to get the selected item from menu)</li>
    </ul>
    </li>
    <li>Creating createNewContactDialog() method(to display pop up window)</li>
</ul>

**<h3>Collections</h3>**
<ul>
    <li>Using ArrayList class
    <ul>
        <li>Using add() method</li>
        <li>ArrayList class is upcasted to List class</li>
        <li>Using reverseOrder() method</li>
        <li>Using indexOf() method under ArrayList</li>
    </ul>
    </li>
    <li>Using HashMap class
    <ul>
        <li>Using put() method to add data</li>
    </ul>
    </li>
    <li>Using ArrayAdapter class
    <ul>
        <li>Using ArrayAdapter class(to populate the Spinner with elements in ArrayList</li>
        <li>Using setAdapter() method</li>
    </ul>
    </li>
    <li>Using MultiMap class
    <ul>
        <li>To store many values under one key</li>
        <li>Using put() method</li>
    </ul>
    </li>
    <li>Using Collection class
    <ul>
        <li>Using sort() method</li>
    </ul>
    </li>

</ul>

**<h3>Control Passing</h3>**
<ul>
    <li>Using Intent class
    <ul>
        <li>Using putExtra() method of Intent class(to send the string message to another activity)</li>
        <li>To move to another activity</li>
        <li>Using getIntent().getStringExtra() methods of Intent class</li>
    </ul>
    </li>

</ul>

**<h3>Other</h3>**
<ul>
    <li>Using TextUtils class
        <ul>
             <li>Using isEmpty() method of TextUtils class to compare strings</li>
        </ul>
    </li>
    <li>Using Toast class
        <ul>
            <li>Using makeText() method of Toast class(to display a message on the activity)</li>
        </ul>
    </li>
    <li>Using getApplicationContext() method</li>
    <li>Using StringBuilder class
        <ul>
             <li>Using append() method under StringBuilder class</li>
        </ul>
    </li>
    <li>Using parseInt() method in Integer class</li>
    <li>Using parseDouble() method in Double class</li>
</ul>

