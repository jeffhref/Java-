(# Java-
#sistema de reserva de vuelos#
import java.util.Scanner;

public class SistemaReservasVuelo {

    // ===== CONSTANTES DEL SISTEMA =====
    static final int TOTAL_ASIENTOS = 5;
    static final double PRECIO_BOLETO = 200.0;
    static final int TIEMPO_LIMITE_HORAS = 24;
    static final double MULTA_CANCELACION = 0.20;
    static final int PESO_MAXIMO_EQUIPAJE = 30; // kg
    static final int MAX_MALETAS = 2;
    static final double COSTO_POR_KG_EXTRA = 10.0;

    // ===== VARIABLE GLOBAL =====
    static int asientosDisponibles = TOTAL_ASIENTOS;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int opcion;

        do {
            System.out.println("\n===== SISTEMA DE RESERVA DE VUELOS =====");
            System.out.println("Asientos disponibles: " + asientosDisponibles);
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
                    System.out.println("Saliendo del sistema...");
                    break;
                default:
                    System.out.println("Opción inválida.");
            }

        } while (opcion != 3);

        sc.close();
    }

    // ===== MÉTODO PARA RESERVAR =====
    public static void reservarVuelo(Scanner sc) {

        if (asientosDisponibles <= 0) {
            System.out.println("❌ No hay asientos disponibles.");
            return;
        }

        sc.nextLine(); // limpiar buffer
        System.out.print("Nombre del pasajero: ");
        String nombre = sc.nextLine();

        System.out.println("Tipo de boleto:");
        System.out.println("1. Nacional");
        System.out.println("2. Internacional");
        int tipoBoleto = sc.nextInt();

        String ruta = (tipoBoleto == 1) ? "Ruta Nacional" : "Ruta Internacional";

        System.out.print("Cantidad de maletas: ");
        int maletas = sc.nextInt();

        if (maletas > MAX_MALETAS) {
            System.out.println("❌ Supera el máximo de maletas permitidas.");
            return;
        }

        System.out.print("Peso total del equipaje (30kg): ");
        double peso = sc.nextDouble();

        double costoExtra = 0;

        if (peso > PESO_MAXIMO_EQUIPAJE) {
            double exceso = peso - PESO_MAXIMO_EQUIPAJE;
            costoExtra = exceso * COSTO_POR_KG_EXTRA;
            System.out.println("⚠ Exceso de equipaje: " + exceso + " kg");
            System.out.println("Costo adicional: $" + costoExtra);
        }

        double precioFinal = PRECIO_BOLETO + costoExtra;
        asientosDisponibles--;

        System.out.println("\n✅ RESERVA CONFIRMADA");
        System.out.println("Pasajero: " + nombre);
        System.out.println("Ruta: " + ruta);
        System.out.println("Precio final: $" + precioFinal);
        System.out.println("Asientos restantes: " + asientosDisponibles);
    }

    // ===== MÉTODO PARA CANCELAR =====
    public static void cancelarVuelo(Scanner sc) {

        System.out.print("Horas restantes antes del vuelo: ");
        int horas = sc.nextInt();

        double multa = 0;
        double montoDevuelto;

        if (horas < TIEMPO_LIMITE_HORAS) {
            multa = PRECIO_BOLETO * MULTA_CANCELACION;
            montoDevuelto = PRECIO_BOLETO - multa;
            System.out.println("❗ Cancelación fuera del tiempo permitido");
            System.out.println("Multa aplicada (20%): $" + multa);
        } else {
            montoDevuelto = PRECIO_BOLETO;
            System.out.println("✅ Cancelación dentro del tiempo permitido");
        }

        asientosDisponibles++;

        System.out.println("Monto devuelto: $" + montoDevuelto);
        System.out.println("Asientos disponibles ahora: " + asientosDisponibles);
    }
}
