# Java-
#sistema de reserva de vuelos#
import java.util.Scanner;

public class SistemaReservasVuelo {

    // Variables globales
    static int asientosDisponibles = 5;
    static final double PRECIO_BOLETO = 200.0;
    static final int TIEMPO_LIMITE_HORAS = 24;
    static final double MULTA_CANCELACION = 0.20;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int opcion;

        do {
            System.out.println("\n===== SISTEMA DE RESERVA DE VUELOS =====");
            System.out.println("1. Reservar vuelo");
            System.out.println("2. Cancelar vuelo");
            System.out.println("3. Salir");
            System.out.print("Seleccione una opción: ");
            opcion = sc.nextInt();

            switch (opcion) {
                case 1:
                    reservarVuelo(sc);
                    break;
                case 2:
                    cancelarVuelo(sc);
                    break;
                case 3:
                    System.out.println("Gracias por usar el sistema.");
                    break;
                default:
                    System.out.println("Opción no válida.");
            }

        } while (opcion != 3);

        sc.close();
    }

    // Función para reservar vuelo
    public static void reservarVuelo(Scanner sc) {
        if (asientosDisponibles <= 0) {
            System.out.println("No hay asientos disponibles.");
            return;
        }

        sc.nextLine(); // limpiar buffer
        System.out.print("Nombre del pasajero: ");
        String nombre = sc.nextLine();

        System.out.println("Tipo de boleto:");
        System.out.println("1. Nacional");
        System.out.println("2. Internacional");
        int tipoBoleto = sc.nextInt();

        String ruta = (tipoBoleto == 1) ? "Dentro del país" : "Fuera del país";

        System.out.print("Cantidad de maletas: ");
        int maletas = sc.nextInt();

        System.out.print("Peso total del equipaje (kg): ");
        double peso = sc.nextDouble();

        if (maletas > 2 || peso > 30) {
            System.out.println("Equipaje excede lo permitido. Reserva cancelada.");
            return;
        }

        asientosDisponibles--;

        System.out.println("\nReserva exitosa ✅");
        System.out.println("Pasajero: " + nombre);
        System.out.println("Ruta: " + ruta);
        System.out.println("Asientos restantes: " + asientosDisponibles);
    }

    // Función para cancelar vuelo
    public static void cancelarVuelo(Scanner sc) {
        System.out.print("¿Cuántas horas faltan para el vuelo?: ");
        int horas = sc.nextInt();

        double montoFinal = PRECIO_BOLETO;

        if (horas < TIEMPO_LIMITE_HORAS) {
            double multa = PRECIO_BOLETO * MULTA_CANCELACION;
            montoFinal -= multa;
            System.out.println("Cancelación fuera de tiempo.");
            System.out.println("Multa aplicada: $" + multa);
        }

        asientosDisponibles++;

        System.out.println("Cancelación realizada ✅");
        System.out.println("Monto devuelto: $" + montoFinal);
    }
}
