# Warehouse_Order_Tracking_System
A web app that tracks orders, status, priority, machine line, due date, and assigned employee.
from flask import Flask, request, redirect, url_for, render_template_string, Response
import sqlite3
import csv
from io import StringIO
from datetime import date

app = Flask(__name__)
DB_NAME = "orders.db"


def get_db():
    conn = sqlite3.connect(DB_NAME)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    conn = get_db()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS orders (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            order_number TEXT NOT NULL,
            status TEXT NOT NULL,
            priority TEXT NOT NULL,
            machine_line TEXT NOT NULL,
            due_date TEXT NOT NULL,
            assigned_employee TEXT NOT NULL,
            notes TEXT
        )
    """)
    conn.commit()
    conn.close()


@app.route("/")
def index():
    status = request.args.get("status", "")
    priority = request.args.get("priority", "")
    search = request.args.get("search", "")

    query = "SELECT * FROM orders WHERE 1=1"
    params = []

    if status:
        query += " AND status = ?"
        params.append(status)

    if priority:
        query += " AND priority = ?"
        params.append(priority)

    if search:
        query += """
            AND (
                order_number LIKE ?
                OR machine_line LIKE ?
                OR assigned_employee LIKE ?
            )
        """
        search_value = f"%{search}%"
        params.extend([search_value, search_value, search_value])

    query += " ORDER BY due_date ASC"

    conn = get_db()
    orders = conn.execute(query, params).fetchall()

    total_orders = conn.execute("SELECT COUNT(*) FROM orders").fetchone()[0]
    pending_orders = conn.execute(
        "SELECT COUNT(*) FROM orders WHERE status = 'Pending'"
    ).fetchone()[0]
    in_progress_orders = conn.execute(
        "SELECT COUNT(*) FROM orders WHERE status = 'In Progress'"
    ).fetchone()[0]
    completed_orders = conn.execute(
        "SELECT COUNT(*) FROM orders WHERE status = 'Completed'"
    ).fetchone()[0]

    conn.close()

    return render_template_string(
        TEMPLATE,
        orders=orders,
        today=str(date.today()),
        total_orders=total_orders,
        pending_orders=pending_orders,
        in_progress_orders=in_progress_orders,
        completed_orders=completed_orders,
        status=status,
        priority=priority,
        search=search
    )


@app.route("/add", methods=["POST"])
def add_order():
    order_number = request.form["order_number"]
    status = request.form["status"]
    priority = request.form["priority"]
    machine_line = request.form["machine_line"]
    due_date = request.form["due_date"]
    assigned_employee = request.form["assigned_employee"]
    notes = request.form.get("notes", "")

    conn = get_db()
    conn.execute("""
        INSERT INTO orders (
            order_number,
            status,
            priority,
            machine_line,
            due_date,
            assigned_employee,
            notes
        )
        VALUES (?, ?, ?, ?, ?, ?, ?)
    """, (
        order_number,
        status,
        priority,
        machine_line,
        due_date,
        assigned_employee,
        notes
    ))
    conn.commit()
    conn.close()

    return redirect(url_for("index"))


@app.route("/edit/<int:order_id>", methods=["GET", "POST"])
def edit_order(order_id):
    conn = get_db()

    if request.method == "POST":
        conn.execute("""
            UPDATE orders
            SET order_number = ?,
                status = ?,
                priority = ?,
                machine_line = ?,
                due_date = ?,
                assigned_employee = ?,
                notes = ?
            WHERE id = ?
        """, (
            request.form["order_number"],
            request.form["status"],
            request.form["priority"],
            request.form["machine_line"],
            request.form["due_date"],
            request.form["assigned_employee"],
            request.form.get("notes", ""),
            order_id
        ))
        conn.commit()
        conn.close()
        return redirect(url_for("index"))

    order = conn.execute(
        "SELECT * FROM orders WHERE id = ?",
        (order_id,)
    ).fetchone()

    conn.close()

    return render_template_string(EDIT_TEMPLATE, order=order)


@app.route("/delete/<int:order_id>")
def delete_order(order_id):
    conn = get_db()
    conn.execute("DELETE FROM orders WHERE id = ?", (order_id,))
    conn.commit()
    conn.close()

    return redirect(url_for("index"))


@app.route("/export")
def export_csv():
    conn = get_db()
    orders = conn.execute("SELECT * FROM orders ORDER BY due_date ASC").fetchall()
    conn.close()

    output = StringIO()
    writer = csv.writer(output)

    writer.writerow([
        "ID",
        "Order Number",
        "Status",
        "Priority",
        "Machine Line",
        "Due Date",
        "Assigned Employee",
        "Notes"
    ])

    for order in orders:
        writer.writerow([
            order["id"],
            order["order_number"],
            order["status"],
            order["priority"],
            order["machine_line"],
            order["due_date"],
            order["assigned_employee"],
            order["notes"]
        ])

    return Response(
        output.getvalue(),
        mimetype="text/csv",
        headers={
            "Content-Disposition": "attachment; filename=warehouse_orders.csv"
        }
    )


TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Warehouse Order Tracker</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            margin: 0;
            padding: 20px;
            color: #222;
        }

        h1 {
            margin-bottom: 5px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            margin: 20px 0;
        }

        .card {
            background: white;
            padding: 18px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        .card h2 {
            margin: 0;
            font-size: 28px;
        }

        .card p {
            margin: 5px 0 0;
            color: #666;
        }

        form, .filters {
            background: white;
            padding: 18px;
            border-radius: 8px;
            margin-bottom: 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        input, select, textarea {
            padding: 10px;
            margin: 6px 0;
            width: 100%;
            box-sizing: border-box;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        textarea {
            resize: vertical;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
        }

        button, .button {
            background: #1f2937;
            color: white;
            padding: 10px 14px;
            border: none;
            border-radius: 5px;
            text-decoration: none;
            cursor: pointer;
            display: inline-block;
            margin-top: 10px;
        }

        .button.secondary {
            background: #4b5563;
        }

        .button.danger {
            background: #b91c1c;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            border-radius: 8px;
            overflow: hidden;
        }

        th {
            background: #111827;
            color: white;
            padding: 12px;
            text-align: left;
        }

        td {
            padding: 12px;
            border-bottom: 1px solid #e5e7eb;
        }

        tr.overdue {
            background: #fee2e2;
        }

        .priority-high {
            font-weight: bold;
            color: #b91c1c;
        }

        .priority-medium {
            color: #b45309;
        }

        .priority-low {
            color: #047857;
        }

        .status {
            padding: 5px 8px;
            border-radius: 4px;
            font-size: 13px;
            font-weight: bold;
        }

        .pending {
            background: #fef3c7;
            color: #92400e;
        }

        .progress {
            background: #dbeafe;
            color: #1d4ed8;
        }

        .completed {
            background: #dcfce7;
            color: #166534;
        }

        .actions a {
            margin-right: 8px;
        }
    </style>
</head>
<body>
<div class="container">

    <h1>Warehouse Order Tracker</h1>
    <p>Track orders, priority, machine line, due dates, and assigned employees.</p>

    <div class="cards">
        <div class="card">
            <h2>{{ total_orders }}</h2>
            <p>Total Orders</p>
        </div>
        <div class="card">
            <h2>{{ pending_orders }}</h2>
            <p>Pending</p>
        </div>
        <div class="card">
            <h2>{{ in_progress_orders }}</h2>
            <p>In Progress</p>
        </div>
        <div class="card">
            <h2>{{ completed_orders }}</h2>
            <p>Completed</p>
        </div>
    </div>

    <form action="/add" method="POST">
        <h2>Add New Order</h2>

        <div class="form-grid">
            <div>
                <label>Order Number</label>
                <input type="text" name="order_number" required>
            </div>

            <div>
                <label>Status</label>
                <select name="status" required>
                    <option>Pending</option>
                    <option>In Progress</option>
                    <option>Completed</option>
                </select>
            </div>

            <div>
                <label>Priority</label>
                <select name="priority" required>
                    <option>High</option>
                    <option>Medium</option>
                    <option>Low</option>
                </select>
            </div>

            <div>
                <label>Machine Line</label>
                <input type="text" name="machine_line" placeholder="Line 1, Line 2, Baler, Warping" required>
            </div>

            <div>
                <label>Due Date</label>
                <input type="date" name="due_date" required>
            </div>

            <div>
                <label>Assigned Employee</label>
                <input type="text" name="assigned_employee" required>
            </div>
        </div>

        <label>Notes</label>
        <textarea name="notes" rows="3"></textarea>

        <button type="submit">Add Order</button>
    </form>

    <div class="filters">
        <h2>Search / Filter Orders</h2>

        <form method="GET" action="/">
            <div class="form-grid">
                <div>
                    <label>Search</label>
                    <input type="text" name="search" value="{{ search }}" placeholder="Order, machine, employee">
                </div>

                <div>
                    <label>Status</label>
                    <select name="status">
                        <option value="">All</option>
                        <option value="Pending" {% if status == "Pending" %}selected{% endif %}>Pending</option>
                        <option value="In Progress" {% if status == "In Progress" %}selected{% endif %}>In Progress</option>
                        <option value="Completed" {% if status == "Completed" %}selected{% endif %}>Completed</option>
                    </select>
                </div>

                <div>
                    <label>Priority</label>
                    <select name="priority">
                        <option value="">All</option>
                        <option value="High" {% if priority == "High" %}selected{% endif %}>High</option>
                        <option value="Medium" {% if priority == "Medium" %}selected{% endif %}>Medium</option>
                        <option value="Low" {% if priority == "Low" %}selected{% endif %}>Low</option>
                    </select>
                </div>
            </div>

            <button type="submit">Apply Filters</button>
            <a class="button secondary" href="/">Clear</a>
            <a class="button secondary" href="/export">Export CSV</a>
        </form>
    </div>

    <table>
        <thead>
            <tr>
                <th>Order #</th>
                <th>Status</th>
                <th>Priority</th>
                <th>Machine Line</th>
                <th>Due Date</th>
                <th>Assigned Employee</th>
                <th>Notes</th>
                <th>Actions</th>
            </tr>
        </thead>

        <tbody>
            {% for order in orders %}
            <tr class="{% if order['due_date'] < today and order['status'] != 'Completed' %}overdue{% endif %}">
                <td>{{ order["order_number"] }}</td>

                <td>
                    {% if order["status"] == "Pending" %}
                        <span class="status pending">Pending</span>
                    {% elif order["status"] == "In Progress" %}
                        <span class="status progress">In Progress</span>
                    {% else %}
                        <span class="status completed">Completed</span>
                    {% endif %}
                </td>

                <td class="
                    {% if order['priority'] == 'High' %}priority-high{% endif %}
                    {% if order['priority'] == 'Medium' %}priority-medium{% endif %}
                    {% if order['priority'] == 'Low' %}priority-low{% endif %}
                ">
                    {{ order["priority"] }}
                </td>

                <td>{{ order["machine_line"] }}</td>
                <td>{{ order["due_date"] }}</td>
                <td>{{ order["assigned_employee"] }}</td>
                <td>{{ order["notes"] }}</td>

                <td class="actions">
                    <a href="/edit/{{ order['id'] }}">Edit</a>
                    <a href="/delete/{{ order['id'] }}" onclick="return confirm('Delete this order?')">Delete</a>
                </td>
            </tr>
            {% else %}
            <tr>
                <td colspan="8">No orders found.</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>

</div>
</body>
</html>
"""


EDIT_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Edit Order</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        input, select, textarea {
            width: 100%;
            padding: 10px;
            margin: 6px 0 14px;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        button, .button {
            background: #1f2937;
            color: white;
            padding: 10px 14px;
            border: none;
            border-radius: 5px;
            text-decoration: none;
            cursor: pointer;
        }

        .button {
            background: #4b5563;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Edit Order</h1>

    <form method="POST">
        <label>Order Number</label>
        <input type="text" name="order_number" value="{{ order['order_number'] }}" required>

        <label>Status</label>
        <select name="status" required>
            <option {% if order['status'] == 'Pending' %}selected{% endif %}>Pending</option>
            <option {% if order['status'] == 'In Progress' %}selected{% endif %}>In Progress</option>
            <option {% if order['status'] == 'Completed' %}selected{% endif %}>Completed</option>
        </select>

        <label>Priority</label>
        <select name="priority" required>
            <option {% if order['priority'] == 'High' %}selected{% endif %}>High</option>
            <option {% if order['priority'] == 'Medium' %}selected{% endif %}>Medium</option>
            <option {% if order['priority'] == 'Low' %}selected{% endif %}>Low</option>
        </select>

        <label>Machine Line</label>
        <input type="text" name="machine_line" value="{{ order['machine_line'] }}" required>

        <label>Due Date</label>
        <input type="date" name="due_date" value="{{ order['due_date'] }}" required>

        <label>Assigned Employee</label>
        <input type="text" name="assigned_employee" value="{{ order['assigned_employee'] }}" required>

        <label>Notes</label>
        <textarea name="notes" rows="4">{{ order['notes'] }}</textarea>

        <button type="submit">Save Changes</button>
        <a class="button" href="/">Cancel</a>
    </form>
</div>

</body>
</html>
"""


if __name__ == "__main__":
    init_db()
    app.run(debug=True)
