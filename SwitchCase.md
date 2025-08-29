`

namespace CSharp_Basics
{
    class Program
    {
        static void Main(string[] args)
        {
            char gradeLetter = 'A';
            string gradeDescription;
            switch (gradeLetter)
            {
                case 'A':
                    gradeDescription = "Excellent";
                    break;
                case 'B':
                    gradeDescription = "Good";
                    break;
                case 'C':
                    gradeDescription = "Average";
                    break;
                case 'D':
                    gradeDescription = "Below Average";
                    break;
                case 'F':
                    gradeDescription = "Failing";
                    break;
                default:
                    gradeDescription = "Invalid Grade";
                    break;
            
            }

            System.Console.WriteLine(gradeDescription);
            System.Console.ReadKey();
        }
    }
}`